# RUNEBLOCK – Tháp Phù Văn
### Game Design Document · Bản portfolio · Tuấn (TuanNor) · 12/2026

> Tài liệu này giữ lại các quyết định có tính cấu trúc và lý do đằng sau chúng. Bảng số đầy đủ (quái, bảo vật, lịch sử cân bằng) nằm trong [GDD đầy đủ](GDD_Runeblock.md).

---

## 1. Định vị

| | |
|---|---|
| **High concept** | Block puzzle với chiều sâu build của roguelite. Mỗi hàng xóa là một câu thần chú |
| **Thể loại** | Hybrid-casual: Block Puzzle × Roguelite |
| **Nền tảng** | Demo Windows (Unity 6, 2D URP). Mục tiêu thương mại: mobile dọc, một tay |
| **Phiên chơi** | Tầng 1–2 phút · lượt leo 15–20 phút |
| **Phạm vi demo v0.14** | 7 hồi, bản đồ rẽ nhánh, trùm mỗi hồi, hơn 30 bảo vật, balo vật phẩm, sự kiện, cửa hàng |

**Luận điểm sản phẩm.** Block puzzle thắng ở khả năng thu hút và thua ở chiều sâu. Thay vì thêm hệ thống bên ngoài bàn cờ, RUNEBLOCK đặt toàn bộ chiều sâu vào *một biến người chơi đã nhìn thấy sẵn*: màu của khối. Thao tác không đổi, nên chi phí học bằng không; mọi thứ cần học thêm đều gắn với cái màu đang nằm trên bàn.

---

## 2. Design pillars

| Pillar | Dùng để quyết định thế nào |
|---|---|
| **Học trong 5 giây, giỏi trong 50 giờ** | Không thêm thao tác mới. Chiều sâu chỉ được đi vào màu, Ấn, bảo vật |
| **Mọi quyết định đều đủ thông tin** | Ngẫu nhiên được phép, nhưng không được giấu: sát thương, ý định quái, màu khay sau, tỷ lệ màu luôn hiện trên màn hình |
| **Mỗi lượt leo là một build khác** | Hệ thống nào không tạo ra khác biệt giữa các lượt leo thì cắt |
| **Kỹ năng phải được đền đáp, và được đo** | Mọi thay đổi lớn đều qua mô phỏng; nếu người chơi giỏi không thắng nhiều hơn rõ rệt thì thay đổi đó sai |

---

## 3. Core loop và các tầng quyết định

| Nhịp | Thời lượng | Hành động |
|---|---|---|
| Nước đi | 5–10 giây | Chọn khối (khay / Giữ / xoay) → chọn ô → xem trước sát thương → đặt |
| Tầng | 1–2 phút | Đọc điểm yếu và chiêu quái → đánh → khắc Ấn → chọn bảo vật |
| Hồi | vài phút | Chọn đường trên bản đồ → trùm |
| Lượt leo | 15–20 phút | Build hình thành qua Ấn, bảo vật, cấp, vật phẩm |

Chiều sâu nằm ở việc một nước đi phải cân ba tầm cùng lúc:

| Tầm | Câu hỏi |
|---|---|
| Ngắn hạn | Xóa ngay cho an toàn, hay nuôi cụm cùng màu thêm một lượt để kích nổ? |
| Trung hạn | Khối nào vào ô Giữ? Quái yếu Lá thì có nên ưu tiên vùng xanh? |
| Dài hạn | Dồn Ấn vào một màu để tối đa sát thương, hay giữ hai màu để có phòng thủ? |

---

## 4. Hệ thống cốt lõi

### 4.1 Nguyên tố
Bàn 8×8, khay 3 khối, 37 hình dạng. Hiệu ứng tính theo **từng ô bị xóa**:

| Nguyên tố | Sát thương | Phụ |
|---|---|---|
| 🔥 Lửa | 2 | — |
| 🧊 Băng | 1 | +1 Khiên × hệ số đường |
| 🌿 Lá | 1 | +0,5 Máu × hệ số đường |
| ⭐ Vàng | 1 | +1 Vàng |
| 🪨 Đá (do quái tạo) | 0 | Chiếm chỗ |

Lửa là màu tấn công thuần; ba màu còn lại đổi một phần sát thương lấy tài nguyên. Đó là trục đánh đổi đầu tiên người chơi gặp. Mỗi màu có ký hiệu Rune riêng để không phụ thuộc vào khả năng phân biệt màu.

### 4.2 Ngẫu nhiên có kiểm soát: Ấn Nguyên Tố
Khối ngẫu nhiên hoàn toàn, màu rút theo **tỷ lệ màu** (khởi đầu 25% mỗi màu). Sau mỗi tầng, người chơi chọn một: Ấn +10 trọng số cho một màu, hoặc xóa Ấn −10 (sàn 5). Tinh luyện +5 tốn vàng, biến Vàng thành tài nguyên chiến lược.

**Vì sao không dùng túi khối.** v0.2 thử túi khối kiểu deckbuilder và loại ở v0.3. Túi khối cho người chơi nhiều kiểm soát hơn, nhưng phá đúng thứ làm block puzzle dễ chơi: phản xạ "khay nào ra thì xử lý khay đó", và kéo theo một màn quản lý túi. Ấn chỉ *nghiêng* xác suất: dồn hết vào một màu chỉ đạt 70–85%, nên build một màu vẫn phải xử lý khối lạc màu. Đây là chủ ý, không phải giới hạn.

### 4.3 Cộng hưởng và Bùng nổ
- Nhóm **≥ 4 ô cùng màu** chạm đường xóa vỡ theo, có hệ số thưởng tăng theo kích thước.
- Nhóm **≥ 8 ô** kích hiệu ứng riêng của màu.

Hệ thống này tồn tại để tạo **một quyết định rủi ro ở mỗi nước đi**: xóa bây giờ, hay đặt thêm một khối để cụm đủ 8? Chờ thì quái có thể đánh trước và bàn có thể đầy. Để quyết định này không thành đoán mò, mọi ô sẽ vỡ đều sáng lên khi đang kéo khối.

### 4.4 Ô Giữ, xoay, gợi ý
Ô Giữ, xoay tự do, gợi ý nước đi sau 4 giây ngừng tay.

**Quyết định v0.7.** Bản trước giới hạn 1 lượt xoay mỗi tầng để tăng độ khó. Mô phỏng người chơi trung bình cho tỷ lệ thắng chỉ 6–14%. Khi phân tích, điểm nghẽn thật không phải thiếu khối tốt mà là **không nhìn ra chỗ đặt**. Vì vậy hướng sửa là giúp người chơi *nhìn* (gợi ý, xoay tự do), không phải nới thêm may mắn.

### 4.5 Công thức sát thương
```
Cơ bản     = Σ sát thương từng ô (sau Điểm yếu / Kháng)
Hệ số      = Hệ số đường + (Combo − 1) × 0,25 + thưởng cộng hưởng + bảo vật
Sát thương = round(Cơ bản × Hệ số × (1 + 0,06 × (Cấp − 1)) × [bảo vật] + Bùng nổ Lửa) − Giáp
Hệ số đường: 1 ×1 · 2 ×1,5 · 3 ×2 · 4 ×2,5 · 5 ×3
```
Một hàm tính kết quả dùng chung cho đòn thật, cho xem trước và cho bot. Hệ quả: **những gì người chơi thấy luôn khớp với những gì xảy ra**, và số liệu mô phỏng phản ánh đúng game.

---

## 5. Thiết kế quái

### 5.1 Đặc tính
| Đặc tính | Hiệu ứng | Mục đích |
|---|---|---|
| Yếu X | +2 sát thương mỗi ô X | Thưởng thích nghi; cho Băng và Lá vai trò tấn công |
| Kháng X | Ô X gây ít sát thương | Gây áp lực lên build một màu mà không chặn đứng |
| Giáp N | Trừ N mỗi lần xóa | Ép dồn thành đòn lớn thay vì xóa lẻ |
| Đổi pha | Trùm cuối đổi điểm yếu | Kiểm tra độ linh hoạt của build ở cuối game |

### 5.2 Chiêu bàn cờ báo trước
**Vấn đề v0.3:** quái chỉ đếm lượt rồi đánh; lời giải tối ưu giống hệt nhau ở mọi trận, khác biệt chỉ còn là con số.

**Lời giải v0.4:** mỗi quái có chiêu nhắm vào bàn cờ, và **vẽ mục tiêu lên bàn suốt chu kỳ đếm ngược** (3–4 lượt). Telegraph rõ ràng biến đòn đánh thành câu đố có lời giải, thay vì hình phạt bất ngờ.

| Chiêu | Hiệu ứng | Lời giải |
|---|---|---|
| 🪨 Ném đá | Ô có dấu hóa Đá | Lấp ô trước |
| 🥚 Đẻ trứng | Trứng chiếm chỗ, nở ra Đá hoặc hồi máu cho quái | Chặn ô, hoặc xóa đường qua trứng (+vàng) |
| 🔨 Nện | Phá mọi ô trên hàng/cột, cộng vào sát thương | Dọn đường đó |
| 👁 Ánh nhìn | Ô trên đường hóa Đá | Xóa đường trước |
| 🔥 Phun lửa | Đốt ô trên đường; **Băng không cháy** | Xóa đường, hoặc dùng Băng làm lá chắn |
| 👻 Ấn Hồn | Xóa qua Ấn ×1,3, trượt ×0,7 | Nhắm đường qua Ấn |

Chiêu nhắm đường chọn trong **4 đường có nhiều ô của người chơi nhất**: mối đe dọa luôn có thật, nhưng không đoán trước được hoàn toàn.

**Kiểm chứng:** cùng một bot giỏi, có đọc chiêu thắng **35%**, không đọc thắng **20%**. Đây là kỹ năng thật.

---

## 6. Cấu trúc lượt leo

| Hồi | Khu vực | Trùm |
|---|---|---|
| I | Tầng Hầm Đá | Golem Phù Văn |
| II | Hang Nhện | Nữ Hoàng Nhện |
| III | Vực Thẳm | Chúa Tể Vực Thẳm |
| IV | Đèo Băng Vĩnh Cửu | Nữ Vương Băng Giá |
| V | Lò Rèn Mặt Trời | Thần Rèn Phù Văn |
| VI | Đài Thiên Văn Bão Sấm | Người Giữ Sao |
| VII | Ngai Phù Văn Gốc | Kẻ Khắc Đầu Tiên |

- **Bản đồ rẽ nhánh** (tham khảo chế độ chiến dịch *Dice Throne Digital*): trận, tinh anh, sự kiện, cửa hàng, lửa trại, rương. Mục đích: tạo quyết định *giữa* các trận, thứ mà tháp đi thẳng ở v0.5 không có.
- **Cổng đổi luật** trên từng trận tạo biến thể mà không cần thêm nội dung quái.
- **Không ép người chơi vào tinh anh:** kiểm tra trên 2.000 bản đồ sinh ngẫu nhiên, 0 trường hợp bị ép.
- **Quá tải** khi không còn khối đặt được: phạt máu, phá 3 hàng đầy nhất, mất combo. Phạt đủ đau để người chơi quản lý bàn, nhưng không kết thúc lượt leo.

---

## 7. Tiến triển

| Hệ thống | Vai trò |
|---|---|
| **Bảo vật (30+)** | Định hình build; nhiều món gắn với một màu, một số cặp đối lập (Thuần Sắc ↔ Lăng Kính) để hai hướng build cùng khả thi |
| **Cấp Phù Văn** | +6% sát thương, +4 máu tối đa mỗi cấp. Sửa cảm giác "càng leo càng yếu" của v0.7 |
| **Hồi máu theo hồi** | Hồi đầy khi hạ trùm: giữ áp lực trong một hồi, có nhịp nghỉ giữa các hồi |
| **Balo theo cân nặng** | Đánh đổi chất lượng và số lượng vật phẩm |

Các archetype đã xác nhận bằng mô phỏng: **Lửa + Băng** (ổn định nhất), **Một màu Lửa** (trần sát thương cao, dễ vỡ trước quái Kháng Lửa), **Rùa Băng**, **Đa sắc**, **Kinh tế**.

---

## 8. FTUE và khả năng đọc

| Lớp | Cách làm |
|---|---|
| Màn tiêu đề | 3 bước và 4 màu, mỗi màu một dòng |
| Cách chơi | 8 trang, mỗi trang một hình động 3 giây, 2–3 câu |
| Nước đi đầu tiên | Bàn dựng sẵn, chỉ có một nước đúng, có bàn tay diễn mẫu |
| Bong bóng gợi ý | Một cái một lúc, chỉ đúng chỗ, mỗi khái niệm một lần |

Mỗi luật trong game được kiểm theo 5 câu hỏi: người chơi biết luật qua đâu, khi nào luật có hiệu lực, cần làm gì ngay, được cảnh báo ra sao trước khi bị phạt, và sau khi bị phạt có hiểu vì sao không. Ràng buộc mật độ chữ: tối đa 5 khối chữ trên màn hình khi đang chơi.

---

## 9. Cân bằng bằng mô phỏng

Công cụ mô phỏng chạy **đúng logic game**, không giao diện: khoảng 1.000 lượt leo dưới 15 giây. Sáu bot đại diện sáu hồ sơ người chơi. Tham số **K** cho bot chọn ngẫu nhiên trong K nước khá nhất, để mô phỏng người thật không nhìn ra hết nước hay (K = 8: người chơi trung bình; K = 16: người mới).

| Phát hiện | Quyết định |
|---|---|
| Chiêu bàn cờ nới khoảng cách giỏi/bừa từ ~2,7 lần lên ~4 lần | Giữ làm trụ chiều sâu |
| Giới hạn xoay kéo tỷ lệ thắng người trung bình xuống 6–14% | Xoay tự do + gợi ý |
| Khắc Ấn có hướng nhưng xếp khối ngây thơ còn tệ hơn khắc bừa | Xác nhận build phải đi cùng kỹ năng xếp, đúng ý đồ |
| Tinh anh Hồi II–III giết 16–28% lượt chơi dù vào gần đầy máu | Thêm Cấp Phù Văn, bản đồ không ép tinh anh |

**Giới hạn đã biết:** bot không phải người. Bước tiếp theo là playtest 5–10 người để hiệu chỉnh hệ số giữa bot và người thật.

---

## 10. Art và audio direction

- **Khối:** đá cổ khắc Rune, dựng 3D trong Blender, render thành sprite; đáy chữ phát sáng theo màu.
- **Quái và trùm:** dựng 3D; ngoại hình mã hóa đặc tính (vành giáp = Giáp, vương miện = Trùm) để người chơi đọc được mà không cần chữ.
- **VFX xóa theo màu:** sóng lan từ điểm đặt, kết bằng một cú nổ riêng cho từng màu, có hit-stop ở đòn lớn. Đây là khoảnh khắc chính cho video quảng bá.
- **Audio:** mỗi bài nhạc một thể loại riêng; trùm có nhạc riêng và chuyển bài khi còn ít máu; SFX được chỉnh theo giọng của bài đang phát.

---

## 11. Nhật ký quyết định

| Vòng | Vấn đề | Quyết định |
|---|---|---|
| v0.1 → v0.3 | Combo cùng màu phụ thuộc may mắn (1–5%) | Cộng hưởng + Ấn Nguyên Tố |
| v0.2 → v0.3 | Túi khối phá bản chất block puzzle | Bỏ túi, chỉ chỉnh xác suất |
| v0.3 → v0.4 | Quái chỉ khác nhau ở con số | Chiêu bàn cờ báo trước |
| v0.4 → v0.5 | Dạy luật bằng đoạn chữ dài | Hướng dẫn bằng hình, nước đi mẫu, gợi ý theo ngữ cảnh |
| v0.6 → v0.7 | Người mới kẹt vì hướng khối | Xoay tự do, bộ chia khối biết nhìn bàn, gợi ý |
| v0.7 → v0.8 | Càng leo càng thấy yếu | Cấp Phù Văn, tinh anh công bằng |

---

## 12. Rủi ro

| Rủi ro | Giảm thiểu |
|---|---|
| Quá nhiều hệ thống với người chơi block puzzle thuần | Mở khái niệm theo tầng; xem trước sát thương để học bằng mắt |
| Cộng hưởng khó đọc | Highlight ô sẽ vỡ khi kéo, banner khi kích hoạt |
| Một build áp đảo | Đo tỷ lệ thắng theo build sau mỗi lần chỉnh dữ liệu; Kháng và Giáp khắc chế từng hướng |
| Lệch giữa bot và người | Playtest để hiệu chỉnh trước khi cân bằng tiếp |
