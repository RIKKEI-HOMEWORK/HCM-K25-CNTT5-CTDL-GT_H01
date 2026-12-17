# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Nguyễn Hoàng Thành
- **Lớp:** CNTT5
- **Link repository:** https://github.com/RIKKEI-HOMEWORK/HCM-K25-CNTT5-CTDL-GT_H01.git
- **Hệ điều hành (Windows/macOS):**
- **Phiên bản Python (gõ `python --version`):** Python 3.14.10  

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | trường hợp xấu nhất phải duyệt toàn bộ danh sách toàn bộ n phần tử |
| loc_trung | O(n) | trường hợp xấu nhất phải duyệt toàn bộ danh sách toàn bộ n phần tử |
| goi_het | O(n)  | trường hợp xấu nhất phải duyệt toàn bộ danh sách toàn bộ n phần tử |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] enqueue
- [ ] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [ ] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ ] huy_tiem
- [ ] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [ ] hoan_tac đẩy thao tác vào _lam_lai
- [ ] lam_lai
- [ ] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi


```text
def la_doi_xung(ma):
    """Mã quà tặng đối xứng: đọc xuôi và đọc ngược giống nhau thì trả True, ngược lại trả False.
    Ví dụ: la_doi_xung("VXV") trả True; la_doi_xung("VX") trả False."""
    # SUA_LOI
    if len(ma) >= 1:
        return True
    if ma[0] != ma[-1]:
        return False
    return la_doi_xung(ma[1:-1])

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

khi mà trường hợp độ dài mã <1 sẽ không bắt được và gây lỗi
