BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)
1. Nội dung Prompt sau khi tối ưu

Bạn hãy đóng vai Java Debugger / Senior Java Developer có nhiều kinh nghiệm phân tích Stack Trace và gỡ lỗi trong các dự án Spring Boot.

Mục tiêu

Phân tích nguyên nhân gây lỗi, giải thích Root Cause và đề xuất cách sửa an toàn nhất theo nguyên tắc OOP.

Bối cảnh

Tôi đang chạy lớp PaymentProcessor và nhận được lỗi NullPointerException.

Mã nguồn hiện tại
import java.util.Map;

public class PaymentProcessor {
private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}
Stack Trace
Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)
Yêu cầu xử lý
Phân tích Stack Trace từng dòng và xác định chính xác dòng gây lỗi.
Giải thích Root Cause của lỗi NullPointerException.
Giải thích vì sao lỗi xảy ra theo cơ chế hoạt động của Java Runtime.
Đề xuất cách sửa an toàn nhất.
Khởi tạo exchangeRates bằng ConcurrentHashMap.
Không làm mất tính bao đóng (Encapsulation), không chuyển field thành public.
Nếu cần khởi tạo dữ liệu ban đầu, hãy thực hiện thông qua constructor hoặc phương thức thích hợp.
Chỉ ra các rủi ro còn lại (ví dụ: currency không tồn tại trong Map).
Định dạng đầu ra
Phân tích Stack Trace.
Root Cause.
Giải pháp.
Mã nguồn Java hoàn chỉnh sau khi sửa.
Giải thích vì sao cách sửa này tốt hơn các cách sửa khác.
2. Mã nguồn Java đã sửa hoàn chỉnh
   import java.util.Map;
   import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();

        // Dữ liệu mẫu
        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("VND", 25400.0);
    }

    public double processPayment(String currency, double amount) {

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Unsupported currency: " + currency);
        }

        return amount * rate;
    }
}
3. Giải thích lỗi do AI sinh ra
   Phân tích Stack Trace
   Exception in thread "main"

Chương trình bị dừng trong luồng main.

java.lang.NullPointerException

Đối tượng được sử dụng có giá trị null.

Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

Java Runtime cho biết đối tượng exchangeRates chưa được khởi tạo nên không thể gọi phương thức get().

at PaymentProcessor.processPayment(PaymentProcessor.java:7)

Lỗi phát sinh tại dòng:

double rate = exchangeRates.get(currency);
at Main.main(Main.java:8)

Đây là nơi phương thức processPayment() được gọi.

Root Cause

Nguyên nhân gốc rễ là biến thành viên:

private Map<String, Double> exchangeRates;

chỉ được khai báo nhưng chưa được khởi tạo, nên mặc định có giá trị null. Khi gọi:

exchangeRates.get(currency);

Java cố gọi phương thức get() trên một tham chiếu null, dẫn đến NullPointerException.

Giải pháp
Khởi tạo exchangeRates bằng ConcurrentHashMap trong constructor để bảo đảm luôn sẵn sàng sử dụng.
Giữ trường dữ liệu ở mức private final, bảo toàn tính Encapsulation.
Kiểm tra trường hợp currency không tồn tại trong Map và ném IllegalArgumentException thay vì để phát sinh lỗi ở các bước sau.
Vì sao cách sửa này tốt hơn?
Không còn nguy cơ NullPointerException do exchangeRates chưa được khởi tạo.
ConcurrentHashMap an toàn hơn trong môi trường đa luồng so với HashMap.
Không phá vỡ tính đóng gói của lớp (không chuyển thuộc tính thành public hoặc để bên ngoài tự gán).
Xử lý rõ ràng trường hợp mã tiền tệ không hợp lệ, giúp lỗi dễ hiểu và dễ bảo trì hơn.