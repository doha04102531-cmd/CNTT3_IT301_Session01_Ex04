# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
* **Dòng lệnh gây lỗi:** `prices.sort(reverse=True)` — phương thức `list.sort()` sắp xếp **tại chỗ** trên chính list `prices` và trả về `None`, làm mất thứ tự sắp xếp ban đầu của người bán.
**Cách viết lại dùng bản sao đã sắp xếp:**
  ```python
  return sorted(prices, reverse=True)[:k]
  ```
  Bộ nhớ phụ sau khi sửa: O(n) (hàm sorted() tạo một list mới gồm n phần tử đã sắp xếp; phép cắt [:k] tạo thêm một slice tối đa k phần tử với k <= n).
  

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
Chương trình sẽ báo lỗi, đồng thời list prices gốc vẫn bị sắp xếp lại thành giảm dần.
Vì sao: prices.sort(reverse=True) sửa list prices trực tiếp và trả về None, nên ranked nhận giá trị None. Khi thực hiện ranked[:k], Python cố gắng cắt lát trên một đối tượng NoneType vốn không hỗ trợ lập chỉ mục/cắt lát.
## 3. Bản sao trong average_price
Số phần tử tạo thêm với 100.000 sản phẩm: Dòng copy = prices[:] tạo thêm 100.000 phần tử (một list mới kích thước n).

Hàm có cần bản sao này không: Không. Tính trung bình chỉ cần cộng dồn từng giá trị và chia cho số lượng phần tử, không làm thay đổi list đầu vào.

Bộ nhớ phụ:

Trước khi sửa: O(n) (do tạo list copy có n phần tử).

Sau khi sửa: O(1) (chỉ dùng vài biến vô hướng như tổng giá trị và số phần tử).
## 4. ZeroDivisionError và cách sửa
Vì sao lỗi: Khi truyền list rỗng [], copy cũng là [], total = 0 và len(copy) == 0. Phép chia total / len(copy) trở thành 0 / 0, gây ra ZeroDivisionError.

Cách sửa: Kiểm tra list rỗng ở đầu hàm và trả về None:

Python
if not prices:
    return None
## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
Có phải hai list khác nhau không: Không. Lệnh discounted = prices chỉ gán thêm một tên biến (discounted) cùng trỏ tới cùng một đối tượng list trong bộ nhớ với prices.

Lệnh làm giá niêm yết bị giảm: discounted[i] = discounted[i] * (100 - percent) // 100 ghi đè trực tiếp từng phần tử của list chung đó, khiến prices cũng bị giảm theo.
## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
Cách viết lại (không sửa prices, không tạo list mới):

Python
def cheapest_after_discount(prices, percent):
    if not prices:
        return None
    min_price = min(prices)
    return min_price * (100 - percent) // 100

Vì sao không cần tạo list giá sau giảm: Với mức giảm percent (từ 0 đến 100), phép nhân với (100 - percent) và chia nguyên cho 100 bảo toàn thứ tự tăng/giảm (a <= b thì giá sau giảm của a luôn nhỏ hơn hoặc bằng giá sau giảm của b). Do đó, giá thấp nhất sau giảm luôn đến từ giá niêm yết thấp nhất ban đầu (min(prices)), không cần tính và lưu toàn bộ mảng giá sau giảm.
## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` | | |
| `average_price` | | |
| `cheapest_after_discount` | | |