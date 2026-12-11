# Sổ sức khỏe bé Nâu

Sổ theo dõi bé bọ ú Nâu (Teddy, về nhà 29/08/2026) với 3 tab: Tổng thể (cân nặng, nhật ký kèm ảnh), Y tế (cột mốc bệnh, thuốc), Chi phí.

## Cài thành app trên Windows
1. Mở https://thoheohaman.github.io/nau-tracker/ bằng Edge hoặc Chrome.
2. Edge: menu `…` › Ứng dụng › Cài đặt trang này dưới dạng ứng dụng. Chrome: biểu tượng cài đặt ở cuối thanh địa chỉ.
3. App có biểu tượng bé Nâu ở Start menu và thanh taskbar.

## Lưu dữ liệu lên GitHub
Dữ liệu (cân, nhật ký, ảnh, chi tiêu) lưu ở một repo **riêng tư** khác, mặc định `nau-data`:
- `data.json`: toàn bộ số liệu
- `photos/`: ảnh

Bấm nút trạng thái ở góc trên phải app, nhập tài khoản, tên repo và fine-grained token (quyền Contents: Read and write, chỉ cho repo nau-data). Token chỉ lưu trên máy đang dùng.
