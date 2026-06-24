Phần quan trọng của bài này là biến prompt ngắn:

"Tôi bị lỗi NullPointerException ở PaymentProcessor, sửa hộ tôi."

thành một prompt có cấu trúc rõ ràng theo **5 thành phần: Role – Context – Input – Constraints/Processing – Output** để AI không đoán mò và đưa ra cách sửa an toàn.

## **Prompt tối ưu**

Bạn hãy đóng vai trò là một Java Debugger và Senior Java Engineer có kinh nghiệm phân tích Stack Trace, tìm Root Cause và sửa lỗi theo chuẩn OOP.

\[Context\]  
Tôi đang chạy thử lớp PaymentProcessor trong một dự án Java/Spring Boot và chương trình bị sập với lỗi NullPointerException.

\[Mã nguồn gây lỗi\]

import java.util.Map;

public class PaymentProcessor {

    private Map\<String, Double\> exchangeRates; // Chưa được khởi tạo

    public double processPayment(String currency, double amount) {

        double rate \= exchangeRates.get(currency);

        return amount \* rate;  
    }  
}

\[Stack Trace thực tế\]

Exception in thread "main"  
java.lang.NullPointerException:  
Cannot invoke "java.util.Map.get(Object)"  
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)  
at Main.main(Main.java:8)

\[Processing Requirements\]

1. Phân tích Stack Trace từng dòng.  
2. Xác định chính xác Root Cause của lỗi.  
3. Giải thích vì sao NullPointerException xảy ra.  
4. Không được suy đoán ngoài dữ liệu được cung cấp.  
5. Đề xuất cách sửa an toàn nhất.  
6. Phải duy trì tính đóng gói (Encapsulation) của OOP.  
7. Không được chuyển thuộc tính exchangeRates thành public.  
8. Khởi tạo exchangeRates bằng ConcurrentHashMap.  
9. Nếu có rủi ro khác (ví dụ currency không tồn tại trong Map) hãy chỉ ra và xử lý.  
10. Sau khi phân tích xong, sinh mã nguồn Java hoàn chỉnh đã sửa.

\[Expected Output\]

* Phân tích Stack Trace  
* Root Cause  
* Giải pháp sửa lỗi  
* Mã nguồn Java hoàn chỉnh  
* Giải thích vì sao phiên bản mới an toàn hơn

# **Mã nguồn Java đã sửa hoàn chỉnh**

import java.util.Map;  
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map\<String, Double\> exchangeRates;

    public PaymentProcessor() {  
        this.exchangeRates \= new ConcurrentHashMap\<\>();  
    }

    public void addExchangeRate(String currency, double rate) {  
        exchangeRates.put(currency, rate);  
    }

    public double processPayment(String currency, double amount) {

        Double rate \= exchangeRates.get(currency);

        if (rate \== null) {  
            throw new IllegalArgumentException(  
                    "Exchange rate not found for currency: " \+ currency  
            );  
        }

        return amount \* rate;  
    }  
}

# **Giải thích lỗi và cách sửa**

1\. Root Cause

Thuộc tính exchangeRates được khai báo:

private Map\<String, Double\> exchangeRates;

nhưng chưa được khởi tạo.

Giá trị mặc định của một biến tham chiếu trong Java là null.

Khi chương trình thực hiện:

exchangeRates.get(currency);

thì thực chất là:

null.get(currency);

\=\> Java phát sinh NullPointerException.

\--------------------------------------------------

2\. Phân tích Stack Trace

PaymentProcessor.processPayment(PaymentProcessor.java:7)

\=\> Lỗi xảy ra tại dòng:

double rate \= exchangeRates.get(currency);

Main.main(Main.java:8)

\=\> Hàm main gọi processPayment()  
và nhận ngoại lệ từ đó.

\--------------------------------------------------

3\. Cách sửa

Khởi tạo exchangeRates trong constructor:

this.exchangeRates \= new ConcurrentHashMap\<\>();

Điều này đảm bảo Map luôn tồn tại trước khi sử dụng.

\--------------------------------------------------

4\. Vì sao dùng ConcurrentHashMap?

\- Thread-safe.  
\- Phù hợp môi trường Spring Boot nhiều luồng.  
\- Tránh race condition khi nhiều request truy cập cùng lúc.  
\- Không cần synchronized thủ công trong nhiều trường hợp.

\--------------------------------------------------

5\. Bảo toàn Encapsulation

exchangeRates vẫn là:

private final Map\<String, Double\> exchangeRates;

Không cho phép truy cập trực tiếp từ bên ngoài.

Việc thêm dữ liệu phải thông qua phương thức:

addExchangeRate(...)

\=\> Tuân thủ nguyên tắc đóng gói của OOP.

\--------------------------------------------------

6\. Cải thiện độ an toàn

Nếu currency không tồn tại trong Map:

exchangeRates.get(currency)

sẽ trả về null.

Phiên bản mới kiểm tra trường hợp này và ném:

IllegalArgumentException

thay vì để phát sinh NullPointerException ở nơi khác.

**Vì sao prompt này tốt hơn prompt thô?**

* Có **Role**: Java Debugger.  
* Có **Context**: dự án, mã nguồn và lỗi thực tế.  
* Có **Input**: code \+ stack trace đầy đủ.  
* Có **Constraints/Processing**: bắt buộc tìm root cause, giữ encapsulation, dùng `ConcurrentHashMap`.  
* Có **Output**: quy định chính xác những gì AI phải trả lời.

Điều này giúp AI đưa ra lời giải nhất quán, ít suy đoán và sát yêu cầu kỹ thuật hơn nhiều so với câu "sửa hộ tôi".

