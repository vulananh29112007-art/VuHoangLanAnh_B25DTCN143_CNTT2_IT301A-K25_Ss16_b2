# Phân tích và thiết kế: lô thuốc Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lô theo hạn dùng** | Lựa chọn `"1"` (`str`) | In từng lô trên bản chép đã xếp tăng dần theo `(hạn_dùng, mã_lô)` dạng `<mã lô> \| <tên thuốc> \| <hạn dùng>`, ví dụ `L04 \| Siro ho \| 2026-08-05`. | - **Cùng hạn dùng:** lô có mã nhỏ hơn đứng trước (ví dụ `L07` trước `L09` khi cùng `2026-01-01`).<br>- **Kho trống:** in `Lỗi: Kho trống`.<br>- **Kho lớn gần xếp xong (3.001 lô):** Insertion sort hoàn tất trong `< 1 giây`, không sửa list gốc `lots`. |
| **2. Nhập lô mới** | Lựa chọn `"2"`, sau đó nhập:<br>- `code: str` (`Mã lô: `)<br>- `drug: str` (`Tên thuốc: `)<br>- `date_text: str` (`Hạn dùng (YYYY-MM-DD): `) | Chuẩn hóa mã lô viết hoa, bỏ khoảng trắng thừa; thêm `[mã, tên, hạn]` vào cuối kho và in `Đã nhập lô <MÃ>`. | - **Ngày sai dạng** (`2027-1-10`, `10/01/2027`, `2027-13-01`, `2019-05-05`, rỗng...): in `Lỗi: Ngày phải có dạng YYYY-MM-DD hợp lệ`, kho giữ nguyên.<br>- **Mã lô trùng / viết thường** (`l02` trùng `L02`): in `Lỗi: Mã lô đã có: L02`, kho giữ nguyên.<br>- **Mã lô rỗng:** in `Lỗi: Mã lô không được để trống`.<br>- **Tên thuốc rỗng:** in `Lỗi: Tên thuốc không được để trống`. |
| **3. Xuất lô hết hạn trước** | Lựa chọn `"3"` (`str`) | Lấy lô có `(hạn_dùng, mã_lô)` nhỏ nhất ra khỏi kho và in `Xuất lô <MÃ> (<tên thuốc>, hạn <hạn dùng>)`. | - **Cùng hạn dùng:** xuất lô có mã nhỏ hơn trước.<br>- **Kho trống:** ném `ValueError("Kho trống")`, in `Lỗi: Kho trống`. |
| **4. Lô đã hết hạn tính đến ngày** | Lựa chọn `"4"`, sau đó nhập `today_text: str` (`Ngày kiểm tra (YYYY-MM-DD): `) | In danh sách các lô có `hạn_dùng < today` đã xếp tăng dần theo `(hạn_dùng, mã_lô)`. | - **Ranh giới ngày:** lô hết hạn đúng ngày kiểm tra (`hạn_dùng == today`) **chưa** tính là hết hạn.<br>- **Không có lô nào hết hạn** (hoặc kho trống): in `Không có lô hết hạn`.<br>- **Ngày kiểm tra sai dạng:** in `Lỗi: Ngày phải có dạng YYYY-MM-DD hợp lệ`. |
| **5. Thoát / Lựa chọn khác** | Lựa chọn `"5"` hoặc chuỗi khác (`"7"`, `""`...) | Với `"5"`: in `Còn <số lô> lô trong kho. Tạm biệt!` và kết thúc vòng lặp. | - **Lựa chọn ngoài `1..5`:** in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại menu chính. |

## 2. Luồng chương trình

Chương trình chạy theo vòng lặp vô hạn cho tới khi người dùng chọn `5`:

```text
Bắt đầu main():
  lots <- make_lots()
  Lặp vô hạn:
    Gọi show_menu()
    choice <- input("Chọn chức năng (1-5): ").strip()
    Thử (try):
      Nếu choice == "1":
        Nếu lots rỗng -> in "Lỗi: Kho trống"
        Ngược lại -> gọi show_lots(sort_by_expiry(lots))
      Nếu choice == "2":
        Đọc code, drug, date_text
        added_code <- add_lot(lots, code, drug, date_text)
        In f"Đã nhập lô {added_code}"
      Nếu choice == "3":
        code, drug, expiry <- next_to_sell(lots)
        In f"Xuất lô {code} ({drug}, hạn {expiry})"
      Nếu choice == "4":
        Đọc today_text
        expired_lots <- expired(lots, today_text)
        Nếu expired_lots rỗng -> in "Không có lô hết hạn"
        Ngược lại -> gọi show_lots(expired_lots)
      Nếu choice == "5":
        In f"Còn {len(lots)} lô trong kho. Tạm biệt!"
        Thoát vòng lặp (break)
      Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
    Bắt ValueError as error:
      In f"Lỗi: {error}"
```

Mọi hàm nghiệp vụ trong `han_dung.py` chỉ kiểm tra dữ liệu, xử lý trên cấu trúc `list` và ném `ValueError` khi vi phạm quy tắc; mọi thao tác `input()`/`print()` và xử lý ngoại lệ tập trung tại `main.py`.

## 3. So sánh ngày dạng chuỗi

- **Vì sao `YYYY-MM-DD` so sánh như chuỗi cũng đúng thứ tự ngày:**
  - Trong chuẩn `YYYY-MM-DD`, các thành phần được đặt theo thứ tự độ lớn giảm dần từ trái sang phải: **Năm (4 chữ số) -> Tháng (2 chữ số, có `0` đệm) -> Ngày (2 chữ số, có `0` đệm)**.
  - Vì mỗi thành phần đều có độ dài cố định và dùng chữ số ASCII (`'0' < '1' < ... < '9'`), phép so sánh từ điển (lexicographical comparison) từ trái sang phải tương đương hoàn toàn với so sánh thời gian thực: so năm trước, bằng năm mới so tháng, bằng tháng mới so ngày.
  - Ví dụ: `"2026-03-15" < "2026-11-30"` và `"2026-08-05" < "2027-01-10"` đều cho kết quả đúng thứ tự thời gian.
- **Vì sao `DD/MM/YYYY` so sánh chuỗi bị sai:**
  - `DD/MM/YYYY` đặt phần nhỏ nhất (ngày) ở đầu chuỗi. Khi so sánh từ trái sang phải, máy tính so sánh **ngày** trước khi xét đến tháng và năm.
  - Ví dụ cụ thể: xét hai ngày `01/12/2026` (ngày 1 tháng 12 năm 2026) và `15/03/2026` (ngày 15 tháng 3 năm 2026). Về mặt thời gian, `15/03/2026` sớm hơn `01/12/2026`. Tuy nhiên nếu so sánh chuỗi thì `"01/12/2026" < "15/03/2026"` vì ký tự đầu `'0' < '1'`, dẫn đến kết luận sai hoàn toàn.

## 4. Insertion sort: giải thuật, lưu đồ, số phép so sánh

### Giải thuật từng bước
1. Tạo bản sao `result = [lot[:] for lot in lots]` để không làm thay đổi danh sách gốc `lots`.
2. Duyệt chỉ số `i` từ `1` đến `len(result) - 1`:
   - Lưu phần tử đang xét `key = result[i]` và khóa so sánh `key_order = (key[2], key[0])` (cặp `(hạn_dùng, mã_lô)`).
   - Đặt `j = i - 1`.
   - Trong khi `j >= 0` và `(result[j][2], result[j][0]) > key_order`:
     - Dịch phần tử `result[j]` sang phải: `result[j + 1] = result[j]`.
     - Giảm `j` đi `1`.
   - Chèn `key` vào đúng vị trí: `result[j + 1] = key`.
3. Trả về `result`.

### Lưu đồ thuật toán

```mermaid
flowchart TD
    A["Bắt đầu: tạo bản sao result từ lots"] --> B["i = 1"]
    B --> C{"i < len(result)?"}
    C -- "Không" --> D["Trả về result"]
    C -- "Có" --> E["key = result[i], key_order = (key[2], key[0]), j = i - 1"]
    E --> F{"j >= 0 và (result[j][2], result[j][0]) > key_order?"}
    F -- "Có" --> G["result[j + 1] = result[j]; j = j - 1"]
    G --> F
    F -- "Không" --> H["result[j + 1] = key; i = i + 1"]
    H --> C
```

### Phân tích số phép so sánh trong 3 trường hợp (với `n` lô)

1. **Danh sách đã xếp sẵn (trường hợp tốt nhất):**
   - Ở mỗi bước `i` từ `1` đến `n - 1`, phần tử đứng ngay trước `result[i - 1]` đã nhỏ hơn hoặc bằng `key_order`, nên vòng `while` chỉ thực hiện đúng **1 phép so sánh** rồi dừng.
   - Tổng số phép so sánh: `n - 1`, độ phức tạp `O(n)`.
2. **Danh sách gần xếp xong (Bẫy 5: `3.001` lô — `3.000` lô đã theo hạn + `1` lô lệch ở cuối):**
   - `2.999` bước đầu (`i = 1 .. 2999`): mỗi bước chỉ tốn **1 phép so sánh** (tổng `2.999` phép).
   - Riêng lô cuối cùng (`i = 3000`, `L99999` hạn `2026-01-01`) cần dịch lùi về vị trí chỉ số `1`, tốn tối đa `3.000` phép so sánh.
   - Tổng số phép so sánh khoảng `2.999 + 3.000 = 5.999` phép (`O(n)`), nên hoàn tất chỉ trong vài mili-giây (rất nhanh, dưới ngưỡng 1 giây).
3. **Danh sách xếp ngược hoàn toàn (trường hợp xấu nhất):**
   - Ở mỗi bước `i` từ `1` đến `n - 1`, `key` phải dịch về đầu mảng qua toàn bộ `i` phần tử đứng trước, tốn `i` phép so sánh.
   - Tổng số phép so sánh: `1 + 2 + ... + (n - 1) = n(n - 1) / 2`, độ phức tạp `O(n^2)`. Với `n = 3.001`, con số này là `3001 * 3000 / 2 = 4.501.500` phép so sánh.
