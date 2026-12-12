# RUNEBLOCK – Tháp Phù Văn
### Game Pitch · Tuấn (TuanNor) · 12/2026

![RUNEBLOCK](../media/RUNEBLOCK_keyart_1920x1080.png)

> **Block puzzle với chiều sâu build của roguelite: mỗi hàng bạn xóa là một câu thần chú.**

## Tổng quan

| | |
|---|---|
| **Thể loại** | Hybrid-casual: Block Puzzle × Roguelite |
| **Nền tảng** | Demo: Windows (Unity 6, 2D URP). Mục tiêu thương mại: mobile dọc, một tay |
| **Phiên chơi** | Tầng 1–2 phút · lượt leo 15–20 phút |
| **Trạng thái** | Demo v0.14 chơi được: 7 hồi, bản đồ rẽ nhánh, trùm mỗi hồi, nhạc và SFX riêng |
| **Mô hình** | F2P: rewarded ads, Battle Pass trang trí, gói bỏ quảng cáo. Không bán sức mạnh |
| **Tham chiếu** | *Block Blast!* (thao tác) × *Balatro*, *Slay the Spire* (build, bản đồ) |

## Cơ hội

Block puzzle là thể loại có lượng người chơi lớn nhất trên mobile, nhưng chiều sâu gần như bằng không: chi phí thu hút người chơi rẻ, còn khả năng giữ chân và doanh thu trên mỗi người thì thấp. Roguelite thì ngược lại: giữ chân tốt nhưng rào cản vào game cao.

RUNEBLOCK lấy phần dễ vào của block puzzle và phần giữ chân của roguelite. **Thao tác giữ nguyên 100%**; toàn bộ chiều sâu dồn vào một biến duy nhất mà người chơi phải học thêm: **màu của khối**.

## Core loop

**Đặt khối → xóa đường → phép theo màu đánh vào quái → quái phản đòn lên bàn cờ → sau tầng: Ấn, bảo vật, chọn đường.**

| Màu | Khi ô bị xóa |
|---|---|
| 🔥 Lửa | Sát thương gấp đôi |
| 🧊 Băng | Khiên |
| 🌿 Lá | Hồi máu |
| ⭐ Vàng | Tiền để mua nâng cấp |

## Điểm khác biệt

1. **Ngẫu nhiên có kiểm soát.** Khối vẫn ngẫu nhiên hoàn toàn; người chơi chỉ nghiêng *xác suất* màu bằng Ấn Nguyên Tố. Giữ được bản chất "khay nào ra thì xử lý khay đó" mà vẫn có build.
2. **Quyết định rủi ro mỗi nước đi.** Cụm cùng màu từ 4 ô cộng hưởng, từ 8 ô bùng nổ. Xóa ngay cho an toàn, hay nuôi cụm thêm một lượt khi quái sắp đánh?
3. **Quái là câu đố, không phải thanh máu.** Mỗi quái đánh vào bàn cờ theo cách riêng và báo trước vùng nhắm, nên mỗi trận đòi một cách xếp khác.

## Pillars

- **Học trong 5 giây, giỏi trong 50 giờ.**
- **Mọi quyết định đều đủ thông tin:** luôn thấy trước sát thương, ý định của quái, màu khay sau.
- **Mỗi lượt leo là một build khác.**
- **Kỹ năng phải được đền đáp, và được đo.**

## Bằng chứng

- Cân bằng bằng **bot mô phỏng** chạy đúng logic game: đọc chiêu báo trước đưa tỷ lệ thắng từ **20% lên 35%**, chứng minh đây là kỹ năng thật chứ không phải trang trí.
- Mô phỏng người chơi trung bình chỉ ra điểm nghẽn ở FTUE (người mới kẹt vì giới hạn xoay khối), dẫn tới quyết định **bỏ giới hạn xoay** ở v0.7.
- 14 vòng prototype, mỗi vòng ghi rõ vấn đề và lời giải trong GDD.

## Vai trò

Ý tưởng, game design, GDD, cân bằng bằng mô phỏng, art direction và audio direction. Lập trình, 3D (Blender) và nhạc (REAPER) thực hiện cùng công cụ AI theo chỉ đạo thiết kế.

## Liên kết

[Chơi trên itch.io](https://tuannor.itch.io/runeblock) · [Tải demo](https://github.com/TuanNor/runeblock/releases/latest) · [GDD rút gọn](GDD_RUNEBLOCK_portfolio.md) · [GDD đầy đủ](GDD_Runeblock.md)
