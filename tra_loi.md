# C3. Bảng trường hợp cho bộ lọc sắp đến hạn

Định nghĩa: việc sắp đến hạn là việc chưa xong, có hạn là hôm nay hoặc ngày mai theo giờ máy.

| Hàng | Thời điểm | Mong đợi | Lý do chọn |
| --- | --- | --- | --- |
| A | 09:00 07/12/2026 | `T2,T4,T6` | Hàng mẫu, giờ "bình thường": bản đúng và nhiều bản sai đều cho cùng kết quả, nên cần thêm các hàng dưới. |
| B | 06:30 07/12/2026 | `T2,T4,T6` | Trước 07:00 giờ Việt Nam, giờ UTC vẫn là 06/12, nên bản lấy ngày bằng `toISOString()` sẽ ra `T1,T2` thay vì `T2,T4,T6`. |
| C | 23:30 07/12/2026 | `T2,T4,T6` | Gần nửa đêm: bản dùng "24 giờ tới" sẽ bỏ T2 vì hạn 07/12 đã qua mốc 00:00, và ở giờ New York bản dùng UTC sẽ nhảy sang ngày 08. |
| D | 10:00 08/12/2026 | `T4,T6` | T2 (hạn 07/12) đã quá hạn, nên hàng này bắt bản chỉ so `due <= ngày mai` mà quên chặn dưới `due >= hôm nay`, vốn sẽ trả cả T1, T2. |
| E | 10:00 06/12/2026 | `T1,T2` | Hôm nay và ngày mai đều có việc đã xong (T3, T5), nên hàng này bắt bản quên lọc `done`, đồng thời bắt bản chỉ lấy hôm nay hoặc chỉ lấy ngày mai. |
| F | 10:00 31/12/2026 | `T7` | Ngày mai sang tháng và sang năm mới (2027-01-01), nên hàng này bắt bản tính "ngày mai" bằng cách cộng 1 vào chuỗi ngày (ra `2026-12-32`). |
| G | 06:00 02/01/2027 | `''` | Kết quả rỗng và lại là sáng sớm: bản dùng UTC thấy hôm nay là 01/01 nên lấy nhầm T7 (đã quá hạn). Hàng này cũng kiểm T8 (`due: null`) không được lọt vào. |

Ghi chú: mọi thời điểm viết bằng `new Date(năm, tháng-1, ngày, giờ, phút)` là giờ máy, nên kết quả mong đợi giống nhau khi chạy ở giờ Việt Nam, UTC hay New York. Chỉ mã hàm sai mới cho kết quả khác.
