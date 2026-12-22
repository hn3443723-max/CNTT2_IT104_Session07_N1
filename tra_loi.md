| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px | 370,5 px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30px / 37,5 px |

- Khung đặt lịch rộng 100% mà vẫn tràn vì:Trong CSS gốc, mô hình hộp mặc định là content-box. Vì vậy, width: 100% chỉ áp dụng cho phần nội dung, chưa bao gồm padding và border. Khung đặt lịch còn có đệm trái/phải tổng cộng 48 px và viền trái/phải tổng cộng 4 px. Tổng chiều rộng thực tế vì thế lớn hơn phần tử cha 52 px. Khi thêm box-sizing: border-box, chiều rộng 100% đã bao gồm cả nội dung, đệm và viền nên khung không vượt quá phần tử cha.

- Đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt vì:rem được tính dựa trên cỡ chữ gốc của phần tử html, thường do trình duyệt và cài đặt trợ năng của người dùng quyết định. Khi người dùng tăng cỡ chữ, các phần chữ dùng rem có thể tăng theo. Trong khi đó, padding, margin và border dùng px vẫn giữ khoảng cách và độ dày cố định theo đúng yêu cầu đề bài. Nhờ vậy, chữ thích ứng với cài đặt cỡ chữ mà khoảng đệm và viền không tự phóng to.
