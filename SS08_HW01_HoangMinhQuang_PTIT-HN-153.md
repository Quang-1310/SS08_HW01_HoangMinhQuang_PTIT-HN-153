1. Phân tích các trường hợp biên (Edge Cases) khi đọc JSON cũ
Khi nhận chuỗi JSON thô từ hệ thống cũ, các kịch bản lỗi biên cần xử lý bao gồm:

Lỗi cấu trúc JSON: Chuỗi JSON bị hỏng, thiếu dấu đóng mở ngoặc {}, [] hoặc sai cú pháp tổng thể.

Dữ liệu thiếu/Trống (Null/Missing): Trường id bị null hoặc chuỗi rỗng "". Trường amount hoặc status bị thiếu.

Sai kiểu dữ liệu: amount không phải là số mà là chuỗi chứa ký tự (ví dụ: "abc", "100$").

Sai logic nghiệp vụ: amount hợp lệ về kiểu dữ liệu nhưng có giá trị ≤ 0.

Sai định dạng thời gian: transactionDate sai format ISO hoặc không thể parse sang LocalDateTime.

Giá trị Enum không hợp lệ: status chứa các giá trị lạ ngoài "SUCCESS" hoặc "FAILED" (ví dụ: "PENDING", "success" viết thường).

2. Prompt tối ưu thiết kế cho AI
Role: Bạn là một Senior Java Developer chịu trách nhiệm bảo trì hệ thống lõi tại SecureBank.

Task: Hãy viết một class TransactionParser để phân tích và chuẩn hóa chuỗi JSON thô nhận được từ hệ thống cũ thành List<TransactionDTO>.

Technical Constraints:

Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.

Sử dụng Java 17, xuất ra TransactionDTO dưới dạng một Java record gồm các trường: String id, BigDecimal amount, String status, LocalDateTime localDateTime.

Kiểm duyệt dữ liệu biên nghiêm ngặt: >    - Bỏ qua dòng lỗi và tiếp tục xử lý các dòng khác mà không làm sập tiến trình (try-catch cục bộ bên trong vòng lặp hoặc sử dụng custom deserializer/read values).

Điều kiện hợp lệ: id không trống, amount > 0, status chỉ nhận "SUCCESS" hoặc "FAILED".

Ghi log lỗi bằng org.slf4j.Logger cho các dòng bị bỏ qua.

Dry-run CoT Request: Trước khi viết mã nguồn, hãy trình bày luồng suy luận từng bước (Chain of Thought - CoT) giải quyết bài toán và phác thảo thuật toán xử lý chuỗi JSON lỗi bằng ngôn ngữ tự nhiên.

3. Minh chứng chạy thực tế

[AI Response: Luồng suy luận CoT & Thuật toán]
Khởi tạo: Khởi tạo ObjectMapper và cấu hình để không bị lỗi khi gặp thuộc tính lạ nếu có (DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES).

Đọc dữ liệu root: Vì chuỗi JSON là một mảng giao dịch chứa cả dòng lỗi cấu trúc của từng object, ta nên đọc JSON dưới dạng một JsonNode (mảng) thay vì parse thẳng cả List để dễ dàng duyệt qua từng phần tử.

Vòng lặp xử lý: Duyệt qua từng JsonNode trong mảng:

Dùng khối try-catch bao quanh mỗi vòng lặp để cô lập lỗi của từng dòng.

Trích xuất và kiểm tra id: nếu null/empty -> Ghi log, continue.

Trích xuất amount: chuyển sang BigDecimal. Nếu lỗi định dạng hoặc ≤ 0 -> Ghi log, continue.

Trích xuất status: kiểm tra xem có equals với "SUCCESS" hoặc "FAILED" không. Nếu sai -> Ghi log, continue.

Trích xuất transactionDate: parse sang LocalDateTime. Nếu lỗi format -> Ghi log, continue.

Thu thập kết quả: Nếu tất cả hợp lệ, tạo instance của TransactionDTO (record) và thêm vào danh sách kết quả.

Mã nguồn Java 17

package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

public record TransactionDTO(
    String id, 
    BigDecimal amount, 
    String status, 
    LocalDateTime localDateTime
) {}

public class TransactionParser {
    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private final ObjectMapper objectMapper = new ObjectMapper();
    private static final DateTimeFormatter formatter = DateTimeFormatter.ISO_LOCAL_DATE_TIME;

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Chuỗi JSON đầu vào trống.");
            return validTransactions;
        }

        try {
            JsonNode rootNode = objectMapper.readTree(rawJson);
            if (!rootNode.isArray()) {
                log.error("Dữ liệu JSON đầu vào không phải là một mảng.");
                return validTransactions;
            }

            for (JsonNode node : rootNode) {
                try {
                    // 1. Kiểm duyệt ID
                    JsonNode idNode = node.get("id");
                    if (idNode == null || idNode.asText().isBlank()) {
                        log.warn("Bỏ qua giao dịch: ID bị rỗng hoặc thiếu.");
                        continue;
                    }
                    String id = idNode.asText();

                    // 2. Kiểm duyệt Amount
                    JsonNode amountNode = node.get("amount");
                    if (amountNode == null) {
                        log.warn("Bỏ qua giao dịch {}: Thiếu trường amount.", id);
                        continue;
                    }
                    BigDecimal amount;
                    try {
                        amount = new BigDecimal(amountNode.asText());
                        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                            log.warn("Bỏ qua giao dịch {}: Số tiền phải lớn hơn 0 (Amount = {}).", id, amount);
                            continue;
                        }
                    } catch (NumberFormatException e) {
                        log.warn("Bỏ qua giao dịch {}: Sai định dạng số tiền '{}'.", id, amountNode.asText());
                        continue;
                    }

                    // 3. Kiểm duyệt Status
                    JsonNode statusNode = node.get("status");
                    if (statusNode == null) {
                        log.warn("Bỏ qua giao dịch {}: Thiếu trường status.", id);
                        continue;
                    }
                    String status = statusNode.asText();
                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        log.warn("Bỏ qua giao dịch {}: Trạng thái '{}' không hợp lệ.", id, status);
                        continue;
                    }

                    // 4. Kiểm duyệt và Parse Ngày tháng
                    JsonNode dateNode = node.get("transactionDate");
                    if (dateNode == null) {
                        log.warn("Bỏ qua giao dịch {}: Thiếu trường transactionDate.", id);
                        continue;
                    }
                    LocalDateTime localDateTime;
                    try {
                        localDateTime = LocalDateTime.parse(dateNode.asText(), formatter);
                    } catch (Exception e) {
                        log.warn("Bỏ qua giao dịch {}: Định dạng ngày tháng '{}' không hợp lệ.", id, dateNode.asText());
                        continue;
                    }

                    // Thêm vào danh sách nếu hợp lệ
                    validTransactions.add(new TransactionDTO(id, amount, status, localDateTime));

                } catch (Exception e) {
                    log.error("Lỗi hệ thống khi xử lý một dòng giao dịch cụ thể: ", e);
                }
            }
        } catch (Exception e) {
            log.error("Không thể phân tích chuỗi JSON tổng thể (Sai cú pháp cấu trúc): ", e);
        }

        return validTransactions;
    }
}