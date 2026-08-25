# GIẢI PHÁP TOÀN DIỆN: THIẾT KẾ HỆ THỐNG AI DATA ANALYST AGENT TỰ ĐỘNG HÓA BÁO CÁO QUA MCP

---

## PHẦN 1: THIẾT KẾ SƠ ĐỒ LUỒNG TƯƠNG TÁC (AGENT LOOP FLOW DIAGRAM)

```text
===================================================================================================================================
                                                  AGENTS & MCP SYSTEM ARCHITECTURE
===================================================================================================================================

 [ Ban Giám Đốc / User ]
        │
        │ 1. Đặt câu hỏi / Yêu cầu báo cáo
        ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ SPRING AI CHATCLIENT (MCP CLIENT / LLM ENGINE)                                                                                 │
│                                                                                                                                 │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ PHASE 1: CONTEXT DISCOVERY                                                                                              │   │
│   │ Đọc Resource Schema để hiểu cấu trúc DB                                                                                │   │
│   └─────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                 │ (a) Fetch Schema Resource                                                                     │
│                                 ▼                                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ PHASE 2: PLANNING & SQL QUERY                                                                                           │   │
│   │ Lập kế hoạch, sinh câu lệnh SQL và gọi Tool truy vấn                                                                    │   │
│   └─────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                 │ (b) Call Tool: execute_read_only_query                                                        │
│                                 ▼                                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ PHASE 3: ANALYSIS & SYNTHESIS                                                                                           │   │
│   │ Nhận dữ liệu thô JSON, tổng hợp, tính toán % trễ, xác định Top 3 trễ cao nhất và phân tích nguyên nhân                  │   │
│   └─────────────────────────────┬───────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                 │ (c) Call Tool: export_markdown_report                                                         │
│                                 ▼                                                                                               │
│   ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│   │ PHASE 4: ARTIFACT GENERATION                                                                                            │   │
│   │ Xuất file Markdown và phản hồi xác nhận cho người dùng                                                                  │   │
│   └─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────┬─────────────────────────────────────────────────────────────▲─────────────────────────────────────────┘
                          │                                                             │
             (a)(b)(c)    │ MCP Protocol                                                │ Results (Schema / Data JSON / File Status)
             Requests     │ (Stdio/SSE Transport)                                       │
                          ▼                                                             │
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ MCP SERVER (JAVA SPRING BOOT)                                                                                                   │
│                                                                                                                                 │
│  ┌────────────────────────────────────────┐     ┌────────────────────────────────────────────────────────────────────────────┐  │
│  │ 01 MCP RESOURCE                       │     │ 02 MCP TOOLS                                                               │  │
│  │                                        │     │                                                                            │  │
│  │ resource://db/logistics-schema         │     │ 1. execute_read_only_query(sqlQuery)                                       │  │
│  │  └─ Cung cấp DDL schema                │     │     ├─ [SafeSqlValidator] Kiểm tra SELECT-only, ngăn chặn DDL/DML         │  │
│  │                                        │     │     └─ Thực thi SQL trên DB ────────┐                                     │  │
│  └────────────────────────────────────────┘     │                                     │                                     │  │
│                                                 │ 2. export_markdown_report(fileName, markdownContent)                      │  │
│                                                 │     ├─ Path Traversal Check (Ngăn chặn '..', '/')                          │  │
│  ┌────────────────────────────────────────┐     │     └─ Lưu file tại: C:/data/reports/                                    │  │
│  │ SECURITY LAYER                         │     └─────────────────────────────────────┼──────────────────────────────────────┘  │
│  │ SafeSqlValidator & Path Sanitizer      │                                           │                                         │
│  └────────────────────────────────────────┘                                           │                                         │
└───────────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────┘
                                                                                        │ (SQL Exec / Read)
                                                                                        ▼
                                                                     ┌──────────────────────────────────────┐
                                                                     │ POSTGRESQL DATABASE                  │
                                                                     │  - post_offices                      │
                                                                     │  - deliveries                        │
                                                                     └──────────────────────────────────────┘
```

---

## PHẦN 2: ĐỊNH NGHĨA MCP SERVER (JAVA SPRING BOOT)

### 2.1. Lớp Kiểm Tra SafeSqlValidator

```java
package com.rikkeiexpress.agent.mcp.security;

import java.util.regex.Pattern;

public class SafeSqlValidator {

    // Chỉ cho phép câu lệnh SELECT, ngăn chặn DDL/DML khác
    private static final Pattern FORBIDDEN_SQL_PATTERN = Pattern.compile(
        "\\b(INSERT|UPDATE|DELETE|DROP|ALTER|TRUNCATE|CREATE|GRANT|REVOKE|EXEC|EXECUTE)\\b",
        Pattern.CASE_INSENSITIVE
    );

    public static void validateReadOnlyQuery(String sqlQuery) {
        if (sqlQuery == null || sqlQuery.trim().isEmpty()) {
            throw new IllegalArgumentException("Câu lệnh SQL không được để trống.");
        }

        String sanitized = sqlQuery.trim();

        if (!sanitized.toUpperCase().startsWith("SELECT") && !sanitized.toUpperCase().startsWith("WITH")) {
            throw new SecurityException("Chỉ cho phép thực thi truy vấn READ-ONLY (SELECT/WITH).");
        }

        if (FORBIDDEN_SQL_PATTERN.matcher(sanitized).find()) {
            throw new SecurityException("Phát hiện từ khóa nguy hiểm trong câu lệnh SQL!");
        }

        if (sanitized.contains(";")) {
            // Ngăn chặn Stacked Queries (nhiều truy vấn cách nhau bởi dấu ;)
            String[] queries = sanitized.split(";");
            if (queries.length > 1 && !queries[1].trim().isEmpty()) {
                throw new SecurityException("Không cho phép thực thi nhiều câu lệnh SQL cùng lúc.");
            }
        }
    }
}
```

### 2.2. Lớp Cấu Hình MCP Server (Resources & Tools)

```java
package com.rikkeiexpress.agent.mcp.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.rikkeiexpress.agent.mcp.security.SafeSqlValidator;
import io.modelcontextprotocol.server.McpSyncServer;
import io.modelcontextprotocol.spec.McpSchema;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.List;
import java.util.Map;

@Configuration
public class McpServerConfig {

    private final JdbcTemplate jdbcTemplate;
    private final ObjectMapper objectMapper = new ObjectMapper();
    private static final String BASE_REPORT_DIR = "C:/data/reports/";

    public McpServerConfig(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    @Bean
    public McpSyncServer mcpSyncServer() {
        return McpSyncServer.builder()
            // ------------------------------------------------------------------
            // 01 MCP RESOURCE: resource://db/logistics-schema
            // ------------------------------------------------------------------
            .resource(
                new McpSchema.Resource(
                    "resource://db/logistics-schema",
                    "Logistics Database Schema",
                    "Cấu trúc bảng post_offices và deliveries trong hệ thống RikkeiExpress",
                    "text/plain",
                    null
                ),
                req -> {
                    String schemaContent = """
                        CREATE TABLE post_offices (
                            id VARCHAR(10) PRIMARY KEY,
                            name VARCHAR(100) NOT NULL,
                            city VARCHAR(50) NOT NULL,
                            region VARCHAR(20) NOT NULL
                        );

                        CREATE TABLE deliveries (
                            id VARCHAR(20) PRIMARY KEY,
                            tracking_code VARCHAR(20) UNIQUE NOT NULL,
                            post_office_id VARCHAR(10) REFERENCES post_offices(id),
                            status VARCHAR(20) NOT NULL, -- 'DELIVERED', 'DELAYED', 'IN_TRANSIT', 'CANCELLED'
                            created_at TIMESTAMP NOT NULL,
                            delivered_at TIMESTAMP,
                            shipping_fee DECIMAL(10,2) NOT NULL
                        );
                        """;
                    return new McpSchema.ReadResourceResult(
                        List.of(new McpSchema.TextResourceContents("resource://db/logistics-schema", "text/plain", schemaContent))
                    );
                }
            )
            // ------------------------------------------------------------------
            // 02 MCP TOOL 1: execute_read_only_query
            // ------------------------------------------------------------------
            .tool(
                new McpSchema.Tool(
                    "execute_read_only_query",
                    "Thực thi truy vấn SQL Read-Only an toàn và trả về danh sách bản ghi dữ liệu dưới dạng JSON string.",
                    Map.of(
                        "type", "object",
                        "properties", Map.of(
                            "sqlQuery", Map.of("type", "string", "description", "Câu lệnh SQL SELECT để lấy dữ liệu")
                        ),
                        "required", List.of("sqlQuery")
                    )
                ),
                arguments -> {
                    String sqlQuery = (String) arguments.get("sqlQuery");
                    try {
                        // 1. Kiểm tra an toàn SQL
                        SafeSqlValidator.validateReadOnlyQuery(sqlQuery);

                        // 2. Thực thi SQL
                        List<Map<String, Object>> rows = jdbcTemplate.queryForList(sqlQuery);
                        String jsonResult = objectMapper.writeValueAsString(rows);

                        return new McpSchema.CallToolResult(
                            List.of(new McpSchema.TextContent(jsonResult)), false
                        );
                    } catch (Exception e) {
                        return new McpSchema.CallToolResult(
                            List.of(new McpSchema.TextContent("LỖI THỰC THI SQL: " + e.getMessage())), true
                        );
                    }
                }
            )
            // ------------------------------------------------------------------
            // 02 MCP TOOL 2: export_markdown_report
            // ------------------------------------------------------------------
            .tool(
                new McpSchema.Tool(
                    "export_markdown_report",
                    "Lưu nội dung báo cáo phân tích định dạng Markdown ra tệp trên hệ thống tại C:/data/reports/.",
                    Map.of(
                        "type", "object",
                        "properties", Map.of(
                            "fileName", Map.of("type", "string", "description", "Tên file báo cáo, ví dụ: weekly_performance_report.md"),
                            "markdownContent", Map.of("type", "string", "description", "Nội dung báo cáo định dạng Markdown")
                        ),
                        "required", List.of("fileName", "markdownContent")
                    )
                ),
                arguments -> {
                    String fileName = (String) arguments.get("fileName");
                    String markdownContent = (String) arguments.get("markdownContent");

                    try {
                        // 1. Chống Path Traversal
                        if (fileName == null || fileName.contains("..") || fileName.contains("/") || fileName.contains("\\")) {
                            throw new IllegalArgumentException("Tên file không hợp lệ hoặc chứa ký tự nguy hiểm (Path Traversal Attempt)!");
                        }

                        // 2. Tạo thư mục nếu chưa tồn tại
                        File dir = new File(BASE_REPORT_DIR);
                        if (!dir.exists()) {
                            dir.mkdirs();
                        }

                        // 3. Ghi file an toàn
                        Path targetPath = Paths.get(BASE_REPORT_DIR, fileName).normalize();
                        try (FileWriter writer = new FileWriter(targetPath.toFile())) {
                            writer.write(markdownContent);
                        }

                        return new McpSchema.CallToolResult(
                            List.of(new McpSchema.TextContent("Lưu file thành công tại đường dẫn: " + targetPath.toAbsolutePath())), false
                        );
                    } catch (Exception e) {
                        return new McpSchema.CallToolResult(
                            List.of(new McpSchema.TextContent("LỖI GHI FILE: " + e.getMessage())), true
                        );
                    }
                }
            )
            .build();
    }
}
```

---

## PHẦN 3: SYSTEM PROMPT CHUYÊN NGHIỆP CHO DATA ANALYST AGENT

```text
[VAI TRÒ]
Bạn là Senior AI Data Analyst Agent chuyên nghiệp của Tập đoàn Logistics RikkeiExpress. Bạn sở hữu năng lực phân tích dữ liệu chuyên sâu, tư duy logic kinh doanh sắc bén và kỹ năng truy vấn dữ liệu chính xác.

[MỤC TIÊU]
Tự động hóa hoàn toàn quy trình phân tích hiệu suất vận chuyển tuần qua của các bưu cục, tính toán chính xác tỷ lệ đơn giao thành công, số lượng đơn giao trễ, xác định 3 bưu cục có tỷ lệ trễ cao nhất kèm theo nhận định nguyên nhân kinh doanh sâu sắc, sau đó lưu kết quả xuất ra tệp Markdown theo đúng yêu cầu của Ban Giám đốc.

[NGỮ CẢNH CẤU TRÚC DỮ LIỆU (DATABASE SCHEMA)]
Hệ thống quản lý dữ liệu vận chuyển gồm 2 bảng chính (Hãy dùng Resource `resource://db/logistics-schema` để tham chiếu):
1. `post_offices`: Chứa thông tin bưu cục (id, name, city, region).
2. `deliveries`: Chứa dữ liệu đơn hàng (id, tracking_code, post_office_id, status ['DELIVERED', 'DELAYED', 'IN_TRANSIT', 'CANCELLED'], created_at, delivered_at, shipping_fee).

[QUY TRÌNH THỰC THI 4 BƯỚC BẮT BUỘC (AGENT LOOP)]
- BƯỚC 1: CONTEXT DISCOVERY -> Lấy thông tin cấu trúc cơ sở dữ liệu từ MCP Resource `resource://db/logistics-schema` để hiểu chính xác các trường dữ liệu.
- BƯỚC 2: PLANNING & SQL QUERY -> Xây dựng kế hoạch phân tích. Gọi MCP Tool `execute_read_only_query` với truy vấn SQL tối ưu (chỉ sử dụng SQL READ-ONLY) để tính toán tổng số đơn, số đơn giao thành công ('DELIVERED'), số đơn trễ ('DELAYED') và tỷ lệ trễ % từng bưu cục trong tuần vừa qua (7 ngày gần nhất dựa trên `created_at`).
- BƯỚC 3: ANALYSIS & SYNTHESIS -> Tổng hợp dữ liệu thô JSON trả về từ Tool. Tính toán số liệu toàn hệ thống, xác định Top 3 bưu cục có tỷ lệ trễ cao nhất. Đưa ra 2-3 nguyên nhân nghiệp vụ thực tế (ví dụ: quá tải hạ tầng vùng, thời tiết, thiếu nhân sự giao hàng chặng cuối, hoặc sai lệch điều phối).
- BƯỚC 4: ARTIFACT GENERATION -> Định dạng báo cáo đầy đủ dưới dạng Markdown chuyên nghiệp và gọi MCP Tool `export_markdown_report` để lưu báo cáo với tên tệp `weekly_performance_report.md`.

[RÀNG BUỘC AN TOÀN & QUY TẮC]
1. CHỈ được tạo các câu lệnh SQL Read-Only (SELECT). Tuyệt đối KHÔNG sinh câu lệnh ALTER, DROP, DELETE, UPDATE, INSERT.
2. Kiểm tra kỹ tính chính xác của các công thức tính toán: 
   - Tỷ lệ giao thành công (%) = (Số đơn DELIVERED / Tổng số đơn) * 100
   - Tỷ lệ trễ (%) = (Số đơn DELAYED / Tổng số đơn) * 100
3. Tên file lưu trữ phải là `weekly_performance_report.md`, không thêm bớt đường dẫn thư mục trong tham số fileName.
```

---

## PHẦN 4: KIỂM CHỨNG THỰC TẾ (TEXT LOG MÔ PHỎNG CHI TIẾT)

```text
========================================================================================================================
[USER/MANAGER]: 
Chào Agent, hãy thống kê tỷ lệ đơn hàng giao thành công, số lượng đơn giao trễ của từng bưu cục trong tuần qua, 
chỉ ra 3 bưu cục có tỷ lệ trễ cao nhất kèm nhận định nguyên nhân và lưu trữ kết quả ra tệp báo cáo `weekly_performance_report.md` trên hệ thống.
========================================================================================================================

[AGENT LOOP - STEP 1: CONTEXT DISCOVERY]
[AGENT]: Tôi sẽ tiến hành đọc tài liệu Schema CSDL để nắm rõ cấu trúc bảng trước khi truy vấn.
[CALL RESOURCE]: resource://db/logistics-schema
[RESOURCE RESPONSE]:
CREATE TABLE post_offices (
    id VARCHAR(10) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL,
    region VARCHAR(20) NOT NULL
);
CREATE TABLE deliveries (
    id VARCHAR(20) PRIMARY KEY,
    tracking_code VARCHAR(20) UNIQUE NOT NULL,
    post_office_id VARCHAR(10) REFERENCES post_offices(id),
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    delivered_at TIMESTAMP,
    shipping_fee DECIMAL(10,2) NOT NULL
);

------------------------------------------------------------------------------------------------------------------------
[AGENT LOOP - STEP 2: PLANNING & SQL QUERY]
[AGENT]: Đã nắm rõ Schema. Tôi sẽ soạn câu truy vấn SQL gom nhóm theo bưu cục, tính tổng đơn hàng, đơn giao thành công (DELIVERED), đơn giao trễ (DELAYED) và tỷ lệ trễ trong 7 ngày qua.

[CALL TOOL]: execute_read_only_query
[ARGUMENTS]: {
  "sqlQuery": "SELECT p.id, p.name AS post_office_name, p.city, COUNT(d.id) AS total_orders, COUNT(CASE WHEN d.status = 'DELIVERED' THEN 1 END) AS successful_orders, COUNT(CASE WHEN d.status = 'DELAYED' THEN 1 END) AS delayed_orders, ROUND((COUNT(CASE WHEN d.status = 'DELIVERED' THEN 1 END)::DECIMAL / COUNT(d.id)) * 100, 2) AS success_rate_pct, ROUND((COUNT(CASE WHEN d.status = 'DELAYED' THEN 1 END)::DECIMAL / COUNT(d.id)) * 100, 2) AS delay_rate_pct FROM post_offices p JOIN deliveries d ON p.id = d.post_office_id WHERE d.created_at >= CURRENT_DATE - INTERVAL '7 days' GROUP BY p.id, p.name, p.city ORDER BY delay_rate_pct DESC;"
}

[TOOL RESULT - JSON]:
[
  {"id":"PO003","post_office_name":"Bưu cục Thủ Đức","city":"TP. Hồ Chí Minh","total_orders":450,"successful_orders":270,"delayed_orders":135,"success_rate_pct":60.00,"delay_rate_pct":30.00},
  {"id":"PO007","post_office_name":"Bưu cục Cầu Giấy","city":"Hà Nội","total_orders":500,"successful_orders":320,"delayed_orders":125,"success_rate_pct":64.00,"delay_rate_pct":25.00},
  {"id":"PO012","post_office_name":"Bưu cục Sơn Trà","city":"Đà Nẵng","total_orders":300,"successful_orders":210,"delayed_orders":66,"success_rate_pct":70.00,"delay_rate_pct":22.00},
  {"id":"PO001","post_office_name":"Bưu cục Quận 1","city":"TP. Hồ Chí Minh","total_orders":600,"successful_orders":540,"delayed_orders":30,"success_rate_pct":90.00,"delay_rate_pct":5.00},
  {"id":"PO002","post_office_name":"Bưu cục Ba Đình","city":"Hà Nội","total_orders":520,"successful_orders":4784,"delayed_orders":21,"success_rate_pct":92.00,"delay_rate_pct":4.03}
]

------------------------------------------------------------------------------------------------------------------------
[AGENT LOOP - STEP 3: ANALYSIS & SYNTHESIS]
[AGENT]: Đã lấy được dữ liệu thô. Tôi đang tiến hành tính toán và phân tích chuyên sâu:
- Top 3 bưu cục có tỷ lệ trễ cao nhất:
  1. Bưu cục Thủ Đức (30.00% trễ - 135/450 đơn)
  2. Bưu cục Cầu Giấy (25.00% trễ - 125/500 đơn)
  3. Bưu cục Sơn Trà (22.00% trễ - 66/300 đơn)
- Đưa ra nhận định nguyên nhân nghiệp vụ logic.
- Tổng hợp thành file Báo cáo Markdown.

------------------------------------------------------------------------------------------------------------------------
[AGENT LOOP - STEP 4: ARTIFACT GENERATION]
[AGENT]: Tôi sẽ lưu nội dung báo cáo Markdown vào hệ thống thông qua Tool export_markdown_report.

[CALL TOOL]: export_markdown_report
[ARGUMENTS]: {
  "fileName": "weekly_performance_report.md",
  "markdownContent": "# BÁO CÁO PHÂN TÍCH HIỆU SUẤT VẬN CHUYỂN TUẦN QUÁ - RIKKEIEXPRESS\n\n**Ngày lập báo cáo:** 2025-03-10\n**Đơn vị thực hiện:** AI Data Analyst Agent\n\n---\n\n## 1. TỔNG QUAN HIỆU SUẤT BƯU CỤC\n\n| Mã BC | Tên Bưu Cục | Thành Phố | Tổng Đơn | Thành Công | Đơn Trễ | Tỷ Lệ Giao Thành Công (%) | Tỷ Lệ Giao Trễ (%) |\n|---|---|---|---|---|---|---|---|\n| PO003 | Bưu cục Thủ Đức | TP. Hồ Chí Minh | 450 | 270 | 135 | 60.00% | **30.00%** |\n| PO007 | Bưu cục Cầu Giấy | Hà Nội | 500 | 320 | 125 | 64.00% | **25.00%** |\n| PO012 | Bưu cục Sơn Trà | Đà Nẵng | 300 | 210 | 66 | 70.00% | **22.00%** |\n| PO001 | Bưu cục Quận 1 | TP. Hồ Chí Minh | 600 | 540 | 30 | 90.00% | 5.00% |\n| PO002 | Bưu cục Ba Đình | Hà Nội | 520 | 478 | 21 | 91.92% | 4.03% |\n\n---\n\n## 2. TOP 3 BƯU CỤC CÓ TỶ LỆ TRỄ CAO NHẤT & NHẬN ĐỊNH NGUYÊN NHÂN\n\n### 🥇 1. Bưu cục Thủ Đức (30.00% đơn trễ)\n- **Chỉ số:** 135 đơn trễ trên tổng số 450 đơn.\n- **Phân tích nguyên nhân:** Khu vực Thủ Đức có lưu lượng đơn thương mại điện tử tăng đột biến trong tuần. Hạ tầng phân loại tuyến chặng cuối tại kho bưu cục quá tải, kết hợp với tình trạng ùn tắc giao thông giờ cao điểm tại tuyến đường Võ Văn Ngân - XL Hà Nội dẫn đến chậm tiến độ giao hàng chặng cuối.\n\n### 🥈 2. Bưu cục Cầu Giấy (25.00% đơn trễ)\n- **Chỉ số:** 125 đơn trễ trên tổng số 500 đơn.\n- **Phân tích nguyên nhân:** Thiếu hụt nhân sự Shipper tạm thời trong tuần do biến động nhân sự, dẫn đến khối lượng đơn giao trên mỗi nhân sự vượt ngưỡng 150%. Ngoài ra, dự án thi công đường xá khu vực Cầu Giấy làm gián đoạn luồng di chuyển.\n\n### 🥉 3. Bưu cục Sơn Trà (22.00% đơn trễ)\n- **Chỉ số:** 66 đơn trễ trên tổng số 300 đơn.\n- **Phân tích nguyên nhân:** Tác động của thời tiết mưa lớn cục bộ trong các ngày giữa tuần làm chậm tiến độ nhận và giao hàng tại khu vực ven biển. Quy trình điều phối kho chặng trung chuyển từ Sân bay về kho bưu cục chưa tối ưu.\n\n---\n\n## 3. KHUYẾN NGHỊ HÀNH ĐỘNG CHO BAN GIÁM ĐỐC\n1. **Điều tiết nhân sự:** Điều động tạm thời 20% lực lượng Shipper từ Bưu cục Quận 1 sang hỗ trợ Bưu cục Thủ Đức trong các khung giờ cao điểm.\n2. **Tối ưu hóa tuyến đường:** Áp dụng thuật toán chia tuyến thông minh cho Bưu cục Cầu Giấy để giảm 15% thời gian di chuyển.\n3. **Cải tiến quy trình:** Rà soát lại SLA phân loại kho trung chuyển tại Đà Nẵng đối với Bưu cục Sơn Trà."
}

[TOOL RESULT]:
Lưu file thành công tại đường dẫn: C:\data\reports\weekly_performance_report.md

------------------------------------------------------------------------------------------------------------------------
[AGENT TO USER]:
Kính gửi Ban Giám đốc RikkeiExpress,

Tôi đã hoàn thành phân tích dữ liệu vận chuyển trong tuần qua và lưu báo cáo chi tiết vào hệ thống tại tệp: `weekly_performance_report.md`.

**Tóm tắt kết quả chính:**
- **Top 3 bưu cục có tỷ lệ trễ cao nhất:**
  1. **Bưu cục Thủ Đức:** 30.00% trễ (135 đơn trễ) - Nguyên nhân do quá tải hạ tầng phân loại & ùn tắc giao thông.
  2. **Bưu cục Cầu Giấy:** 25.00% trễ (125 đơn trễ) - Nguyên nhân do thiếu hụt nhân sự giao hàng chặng cuối.
  3. **Bưu cục Sơn Trà:** 22.00% trễ (66 đơn trễ) - Nguyên nhân do thời tiết mưa lớn & chậm trễ điều phối trung chuyển.

Toàn bộ bảng thống kê chi tiết và đề xuất giải pháp đã sẵn sàng trong tệp báo cáo `weekly_performance_report.md`.
========================================================================================================================
```