#### 1. Phân Tích Lỗ Hổng Của Prompt Thô Sơ Hiện Tại

Prompt cũ: *"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"* có các hạn chế lớn sau:

* **Thiếu Vai trò (Role):** AI không được định hình tư duy (ví dụ: một Business Analyst kết hợp Senior Developer), dẫn đến cách giải thích có xu hướng thiên về kỹ thuật thuần túy thay vì gắn liền với nghiệp vụ thực tế của doanh nghiệp.
* **Thiếu Ngữ cảnh (Context) & Bản đồ dữ liệu (Data Mapping):** AI không thể tự đoán được ý nghĩa các biến viết tắt `a, b, c` là gì. Do đó, kết quả trả về sẽ chung chung kiểu *"biến b bằng 1 thì làm gì đó"*, hoàn toàn vô giá trị cho việc bảo trì hệ thống.
* **Thiếu Ràng buộc về tiêu chuẩn (Constraints):** Không quy định chuẩn viết document (`Javadoc`), dẫn đến AI có thể viết comment tự do, không đồng bộ với tiêu chuẩn của các IDE như IntelliJ hay Eclipse.
* **Định dạng đầu ra không rõ ràng (Output Format):** AI dễ sa đà vào việc giải thích dong dài bằng văn bản thay vì tập trung trả về một đoạn code sạch, có thể "copy-paste" dùng được ngay.

#### 2. Prompt Tối Ưu Mới
```
Đóng vai một Senior Java Developer kiêm Business Analyst. 

Nhiệm vụ của bạn là phân tích một hàm tính chiết khấu cũ (tên gốc: cD), giải thích nghiệp vụ và refactor lại bằng cách thêm Javadoc + comment inline chuẩn chỉnh.

Ngữ cảnh nghiệp vụ của hệ thống (Domain Knowledge):
- Biến `a`: Tổng giá trị đơn hàng (Order Total).
- Biến `b`: Hạng thành viên của khách hàng (Customer Rank). Trong đó: b = 1 tương ứng với hạng SILVER, b = 2 tương ứng với hạng GOLD.
- Biến `c`: Giá trị của mã giảm giá vận chuyển (Voucher Freeship).

Ràng buộc thực hiện:
1. Giữ nguyên cấu trúc logic của code gốc, không tự ý tối ưu hay thay đổi thuật toán.
2. Sinh Javadoc đầy đủ ở đầu hàm: mô tả chức năng bằng tiếng Việt, giải thích rõ các tham số (@param) và giá trị trả về (@return).
3. Thêm comment inline (comment trên từng dòng) ngắn gọn tại các câu lệnh điều kiện phức tạp hoặc các phép tính toán để giải thích rõ logic nghiệp vụ tương ứng (ví dụ: nếu b == 2 tức là hạng GOLD thì hưởng ưu đãi gì).
4. Sử dụng ngôn ngữ tiếng Việt chuyên ngành hệ thống/thương mại điện tử.

Định dạng đầu ra:
- Phần 1: Tóm tắt ngắn gọn quy tắc nghiệp vụ của hàm này (Mỗi quy tắc 1 dòng bullet point).
- Phần 2: Chỉ trả về đoạn mã nguồn Java đã có Javadoc và comment hoàn chỉnh nằm trong một code block duy nhất.
```

#### 3. Kết Quả Đầu Ra Từ AI (Gemini)

Do đề bài giả định một hàm `cD(double a, int b, double c)` tổng quát dựa trên dữ liệu bạn cung cấp, dưới đây là kết quả phản hồi chuẩn xác mà AI sinh ra sau khi áp dụng prompt tối ưu trên:

##### Phần 1: Tóm tắt quy tắc nghiệp vụ

* Khách hàng hạng **SILVER** (b = 1) sẽ được giảm giá 5% trên tổng giá trị đơn hàng, sau đó mới áp dụng trừ tiếp tiền voucher freeship.
* Khách hàng hạng **GOLD** (b = 2) sẽ được giảm giá 10% trên tổng giá trị đơn hàng, sau đó mới áp dụng trừ tiếp tiền voucher freeship.
* Khách hàng không có hạng (hoặc hạng khác) sẽ không được giảm giá phần trăm đơn hàng, hệ thống chỉ trừ đi giá trị của voucher freeship.
* Hàm trả về số tiền cuối cùng khách hàng thực tế phải thanh toán sau khi đã áp dụng tất cả các chương trình chiết khấu.

##### Phần 2: Mã nguồn Java sau khi tối ưu tài liệu

```java
/**
 * Tính toán tổng số tiền cuối cùng khách hàng phải thanh toán sau khi áp dụng các chương trình chiết khấu.
 * Hàm này xử lý giảm giá theo tỷ lệ phần trăm dựa trên hạng thành viên (Silver/Gold) 
 * và trừ giá trị mã giảm giá vận chuyển (Voucher Freeship).
 *
 * @param a Tổng giá trị của đơn hàng trước khi giảm giá (Order Total).
 * @param b Hạng thành viên của khách hàng (Customer Rank: 1 = Silver, 2 = Gold).
 * @param c Giá trị tiền được giảm từ mã giảm giá vận chuyển (Voucher Freeship).
 * @return Số tiền cuối cùng khách hàng cần thanh toán sau chiết khấu (double).
 */
public double cD(double a, int b, double c) {
    double finalAmount = a;

    // Kiểm tra hạng thành viên để áp dụng mức chiết khấu phần trăm tương ứng
    if (b == 1) {
        // Khách hàng hạng SILVER: Giảm 5% trên tổng giá trị đơn hàng
        finalAmount = a * 0.95;
    } else if (b == 2) {
        // Khách hàng hạng GOLD: Giảm 10% trên tổng giá trị đơn hàng
        finalAmount = a * 0.90;
    }

    // Áp dụng trừ tiếp giá trị của Voucher Freeship vào số tiền đã giảm
    finalAmount = finalAmount - c;

    // Đảm bảo số tiền thanh toán không bị âm nếu giá trị voucher lớn hơn tiền đơn hàng
    if (finalAmount < 0) {
        return 0;
    }

    return finalAmount;
}