# Phân tích tác động của các loại độ phủ mã nguồn

## Bối cảnh

Trong dự án "Hệ thống Quản lý Đơn hàng", đội phát triển báo cáo đạt 90% Line Coverage. Đây là một chỉ số tốt vì cho thấy phần lớn dòng code đã được chạy khi thực thi test. Tuy nhiên, Line Coverage cao không đồng nghĩa với việc logic nghiệp vụ đã được kiểm thử đầy đủ. Nhiều lỗi logic vẫn có thể lọt lên môi trường staging nếu bộ test chỉ tập trung vào việc "chạy qua dòng code" mà không kiểm tra đầy đủ các nhánh điều kiện, các trường hợp thất bại và các tình huống ngoại lệ.

## Phần 1 - Phân tích logic

### 1. Vì sao Line Coverage cao vẫn có thể tiềm ẩn nhiều bug logic?

Line Coverage cho biết tỷ lệ dòng code được thực thi khi chạy test. Ví dụ, nếu dự án có 1.000 dòng code và bộ test chạy qua 900 dòng, dự án đạt 90% Line Coverage.

Tuy nhiên, chỉ số này chỉ trả lời câu hỏi: "Dòng code này đã từng được chạy hay chưa?". Nó không trả lời các câu hỏi quan trọng hơn về chất lượng kiểm thử, chẳng hạn:

- Điều kiện trong câu lệnh `if/else` đã được kiểm thử cả hai kết quả `true` và `false` chưa?
- Kịch bản thành công và kịch bản thất bại của một tính năng đã được kiểm tra đầy đủ chưa?
- Các trường hợp biên như giá trị rỗng, giá trị âm, dữ liệu sai định dạng, hết hàng, thanh toán thất bại có được test không?
- Các khối xử lý ngoại lệ như `try/catch` đã từng được kích hoạt chưa?
- Vòng lặp đã được kiểm tra với các trường hợp 0 phần tử, 1 phần tử và nhiều phần tử chưa?

Vì vậy, một dự án có thể đạt Line Coverage rất cao nhưng vẫn bỏ sót nhiều lỗi logic. Nguyên nhân là test có thể chỉ chạy qua các dòng code theo một đường đi phổ biến, thường là đường đi thành công, trong khi các đường đi thất bại hoặc bất thường chưa được kiểm tra.

Trong hệ thống quản lý đơn hàng, các lỗi logic thường xuất hiện ở những tình huống như:

- Đơn hàng chưa thanh toán nhưng vẫn được cho phép giao hàng.
- Mã giảm giá hết hạn nhưng vẫn được áp dụng.
- Đơn hàng đã hủy nhưng vẫn được hoàn tiền nhiều lần.
- Số lượng tồn kho bằng 0 nhưng hệ thống vẫn cho đặt hàng.
- Thanh toán thất bại nhưng trạng thái đơn hàng vẫn bị cập nhật thành đã thanh toán.

Những lỗi này không nhất thiết bị phát hiện bởi Line Coverage, vì các dòng code liên quan có thể đã được chạy trong một kịch bản khác, nhưng chưa được chạy với đúng nhánh logic gây lỗi.

### 2. Phân biệt Line Coverage và Branch Coverage

| Tiêu chí | Line Coverage | Branch Coverage |
| --- | --- | --- |
| Mục tiêu đo | Đo bao nhiêu dòng code đã được thực thi | Đo bao nhiêu nhánh logic đã được thực thi |
| Đơn vị quan tâm | Dòng lệnh | Đường đi logic, nhánh `true/false`, `case`, `catch` |
| Phù hợp để phát hiện | Code chưa từng được chạy | Nhánh điều kiện chưa từng được kiểm thử |
| Ví dụ | Dòng `if` đã được chạy | Cả nhánh đúng và nhánh sai của `if` đã được chạy |
| Hạn chế | Không biết logic đã được kiểm tra đủ chưa | Khó đạt cao hơn, nhưng phản ánh tốt hơn chất lượng test logic |

Ví dụ:

```javascript
if (status === "PAID") {
    shipOrder();
} else {
    cancelOrder();
}
```

Nếu test chỉ dùng `status = "PAID"`, dòng `if` và hàm `shipOrder()` đã được chạy. Line Coverage có thể ghi nhận rằng các dòng quan trọng đã được thực thi.

Nhưng Branch Coverage sẽ chỉ ra rằng:

- Nhánh `true` của điều kiện `status === "PAID"` đã được test.
- Nhánh `false` chưa được test.

Điều này có nghĩa là trường hợp đơn hàng chưa thanh toán, thanh toán thất bại hoặc bị hủy chưa được kiểm tra.

### 3. Vì sao Branch Coverage quan trọng hơn để tìm lỗi logic tiềm ẩn?

Branch Coverage quan trọng hơn trong bối cảnh này vì nó tập trung vào các đường đi logic của chương trình, không chỉ tập trung vào việc dòng code có được chạy hay không.

Trong các hệ thống nghiệp vụ như quản lý đơn hàng, lỗi thường nằm ở các quyết định logic:

- Nếu đơn hàng đã thanh toán thì cho giao hàng, ngược lại không cho giao.
- Nếu tồn kho đủ thì cho đặt hàng, ngược lại báo hết hàng.
- Nếu mã giảm giá hợp lệ thì áp dụng, ngược lại giữ nguyên tổng tiền.
- Nếu người dùng có quyền thì cho phép thao tác, ngược lại từ chối.
- Nếu thanh toán thất bại thì không cập nhật trạng thái đơn hàng thành đã thanh toán.

Mỗi câu lệnh điều kiện như vậy tạo ra ít nhất hai nhánh logic. Nếu bộ test chỉ chạy nhánh thành công, Line Coverage vẫn có thể cao, nhưng nhánh thất bại sẽ không được kiểm tra. Đây chính là lý do các lỗi logic nhỏ vẫn liên tục lọt lên staging.

Theo quy tắc nghiệp vụ của dự án, mỗi tính năng quan trọng phải được kiểm thử đầy đủ cả kịch bản thành công và thất bại. Branch Coverage hỗ trợ trực tiếp mục tiêu này vì nó giúp QA nhìn thấy nhánh nào đã được test và nhánh nào còn bị bỏ sót.

Nếu dự án đạt 90% Line Coverage nhưng Branch Coverage thấp, điều đó cho thấy bộ test đang chạy qua nhiều dòng code nhưng chưa bao phủ đủ các quyết định logic. Khi đó, mục tiêu chất lượng "dưới 2 lỗi nghiêm trọng mỗi tháng trên staging" sẽ khó đạt được, vì các lỗi trong nhánh phụ, nhánh thất bại hoặc nhánh ngoại lệ vẫn có khả năng bị bỏ sót.

## 4. Ví dụ minh họa

### Ví dụ 1: Xử lý trạng thái đơn hàng

```javascript
function processOrder(order) {
    if (order.status === "PAID") {
        return "Shipping order";
    } else {
        return "Cannot ship unpaid order";
    }
}
```

Test hiện tại:

```javascript
test("should ship paid order", () => {
    const order = { status: "PAID" };

    const result = processOrder(order);

    expect(result).toBe("Shipping order");
});
```

Phân tích:

Test trên chỉ kiểm tra trường hợp đơn hàng đã thanh toán. Khi chạy test, hàm `processOrder` được gọi, điều kiện `order.status === "PAID"` được đánh giá, và nhánh `true` được thực thi.

Nếu file chỉ có một số ít dòng code, Line Coverage có thể rất cao vì nhiều dòng đã được chạy. Tuy nhiên, bộ test vẫn chưa kiểm tra nhánh `else`, tức là trường hợp đơn hàng chưa thanh toán, thanh toán thất bại hoặc bị hủy.

Thiếu sót của Line Coverage:

- Line Coverage cho thấy dòng `if` đã được chạy.
- Nhưng nó không bắt buộc điều kiện phải được kiểm tra với kết quả `false`.
- Nếu logic trong nhánh `else` bị sai, bộ test hiện tại không phát hiện được.

Branch Coverage sẽ phát hiện:

- Nhánh `true`: đã được test.
- Nhánh `false`: chưa được test.

Test nên bổ sung:

```javascript
test("should not ship unpaid order", () => {
    const order = { status: "PENDING" };

    const result = processOrder(order);

    expect(result).toBe("Cannot ship unpaid order");
});
```

Ý nghĩa:

Khi bổ sung test này, Branch Coverage tăng lên vì cả hai nhánh của câu lệnh `if/else` đều đã được kiểm tra. Nếu hệ thống xử lý sai đơn hàng chưa thanh toán, test sẽ thất bại và lỗi được phát hiện sớm hơn.

### Ví dụ 2: Tính tổng tiền và áp dụng mã giảm giá

```python
def calculate_total(amount, coupon_code):
    total = amount

    if coupon_code == "SALE10":
        total = amount * 0.9

    if total < 0:
        total = 0

    return total
```

Test hiện tại:

```python
def test_calculate_total_with_valid_coupon():
    result = calculate_total(1000, "SALE10")
    assert result == 900
```

Phân tích:

Test này chạy qua nhiều dòng code:

- Gán `total = amount`.
- Kiểm tra điều kiện `coupon_code == "SALE10"`.
- Thực thi nhánh đúng và gán `total = amount * 0.9`.
- Kiểm tra điều kiện `total < 0`.
- Trả về `total`.

Do đó, Line Coverage có thể cao. Tuy nhiên, các trường hợp quan trọng vẫn chưa được kiểm tra:

- Không có mã giảm giá.
- Mã giảm giá sai.
- Tổng tiền âm.
- Nhánh `true` của điều kiện `total < 0`.

Thiếu sót của Line Coverage:

- Dòng `if total < 0:` đã được chạy, nhưng chỉ với kết quả `false`.
- Line Coverage không yêu cầu test phải làm cho điều kiện này thành `true`.
- Nếu xử lý tổng tiền âm bị sai, test hiện tại không phát hiện được.

Branch Coverage sẽ phát hiện:

- Điều kiện `coupon_code == "SALE10"`:
  - Nhánh `true`: đã test.
  - Nhánh `false`: chưa test.
- Điều kiện `total < 0`:
  - Nhánh `true`: chưa test.
  - Nhánh `false`: đã test.

Test nên bổ sung:

```python
def test_calculate_total_without_coupon():
    result = calculate_total(1000, None)
    assert result == 1000


def test_calculate_total_with_invalid_coupon():
    result = calculate_total(1000, "INVALID")
    assert result == 1000


def test_calculate_total_with_negative_amount():
    result = calculate_total(-100, None)
    assert result == 0
```

Ý nghĩa:

Sau khi bổ sung các test trên, bộ test không chỉ chạy qua dòng code mà còn kiểm tra đủ các nhánh logic quan trọng. Nếu xử lý mã giảm giá sai, bỏ qua trường hợp không có mã, hoặc tính sai với giá trị âm, test sẽ có khả năng phát hiện lỗi sớm hơn.

## Kết luận

Line Coverage cao là một tín hiệu tốt, nhưng không đủ để đánh giá chất lượng bộ test. Nó chỉ cho biết dòng code đã được thực thi, không cho biết các luồng logic đã được kiểm thử đầy đủ hay chưa.

Với dự án "Hệ thống Quản lý Đơn hàng", QA không nên chỉ dựa vào con số 90% Line Coverage. Cần theo dõi thêm Branch Coverage để đảm bảo các câu lệnh điều kiện, vòng lặp và khối xử lý ngoại lệ đều được kiểm tra ở nhiều hướng khác nhau. Đặc biệt, các tính năng như thanh toán, giảm giá, hủy đơn, hoàn tiền, cập nhật tồn kho và giao hàng cần được test đầy đủ cả kịch bản thành công lẫn thất bại.

Branch Coverage giúp phát hiện các nhánh logic bị bỏ sót, từ đó giảm nguy cơ lỗi nghiêm trọng lọt lên staging và hỗ trợ mục tiêu chất lượng của dự án là có ít hơn 2 lỗi nghiêm trọng mỗi tháng trên môi trường staging.

## Phần 2 - Thực thi
