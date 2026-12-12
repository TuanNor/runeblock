# RUNEBLOCK – Tháp Phù Văn
### Game Design Document · v0.9 (Prototype – 5 hồi, balo, hiệu ứng mới) · 12/12/2026

> **Một câu:** *Block puzzle mà ai cũng chơi được, cộng với chiều sâu build của roguelite. Mỗi hàng bạn xóa là một câu thần chú. Khối vẫn ngẫu nhiên như mọi game xếp hình, nhưng bạn có thể khắc ấn để màu mình cần ra nhiều hơn.*

| Mục | Nội dung |
|---|---|
| Thể loại | Hybrid-casual · Block Puzzle × Roguelite |
| Nền tảng | iOS / Android, màn hình dọc, chơi một tay. Prototype chạy bằng HTML5 |
| Độ tuổi | 12+ |
| Phiên chơi | 1 tầng ≈ 60–120 giây · 1 lượt leo tháp ≈ 15–20 phút |
| Kinh doanh | F2P: quảng cáo có thưởng + Battle Pass mỹ phẩm + gói bỏ quảng cáo. Không bán sức mạnh |
| Engine dự kiến | Unity 6 (2D URP). Prototype chạy trên trình duyệt |
| Prototype | `runeblock/index.html` (mở bằng trình duyệt) · `runeblock/tools/sim.js` (bot cân bằng) |

### Thay đổi qua các phiên bản
| Vấn đề | Cách giải quyết |
|---|---|
| (v0.1) Combo cùng một màu gần như phải nhờ may mắn (xác suất cả đường 8 ô cùng màu chỉ khoảng 1–5%) | **Cộng hưởng**: thưởng cho cụm màu, không đòi cả đường cùng màu. **Ấn Nguyên Tố**: nghiêng tỷ lệ ra màu |
| (v0.1) Người chơi không điều khiển được màu | Có thêm **ô Giữ**, **xem trước màu của khay sau**, **lượt xoay**, **Ấn Nguyên Tố** |
| (v0.2) Túi khối kiểu deckbuilder làm mất tính ngẫu nhiên vốn là bản chất của game xếp hình, và thêm màn quản lý túi rườm rà | **v0.3:** bỏ Túi, thay bằng **Ấn Nguyên Tố**. Khối vẫn ngẫu nhiên hoàn toàn, người chơi chỉ chỉnh *tỷ lệ* màu |
| Quái chỉ khác nhau về chỉ số | Có thêm **Điểm yếu, Kháng, Giáp**, và trùm cuối **đổi điểm yếu theo pha** |
| Bảo vật Thuần Sắc gần như vô dụng | Đổi sang ngưỡng 6/8 ô, thêm ×1,5 khi lần xóa chỉ có một màu, và có **Bùng nổ nguyên tố** hỗ trợ |
| (v0.3) Quái chỉ đếm lượt rồi đánh: con nào cũng chơi theo một cách | **v0.4: Chiêu bàn cờ báo trước.** Mỗi quái nhắm một vùng trên bàn từ trước một chu kỳ, người chơi né, chặn hoặc tận dụng. Mục 4.7b |
| Không biết đòn sắp tới mạnh bao nhiêu | **Xem trước sát thương** trên thanh máu quái khi đang kéo khối |
| (v0.4) Luật giải thích chưa rõ: một đoạn chữ dài ở màn tiêu đề, mẹo chữ đè giữa bàn | **v0.5:** màn tiêu đề 3 bước + 4 màu; màn **Cách chơi** 8 trang có hình động; **nước đi đầu tiên có bàn tay chỉ dẫn**; mỗi khái niệm có **một bong bóng gợi ý chỉ thẳng vào chỗ nó áp dụng**, hiện một lần. Mục 5 |
| (v0.4) Khối ra ngẫu nhiên thuần, đôi khi khay "chết" | **v0.5: bộ chia khối biết nhìn bàn** (vẫn ngẫu nhiên, chỉ nghiêng nhẹ có lợi). Mục 4.2 |
| (v0.6) Có 1 lượt xoay mỗi tầng: người chơi thấy vẫn quá khó. Đo bằng bot "giống người" (chọn ngẫu nhiên trong 8 nước khá nhất) thì chỉ thắng 6–14% và hay Quá tải | **v0.7: xoay vô hạn** (chạm khối là xoay, không tốn gì), bộ chia khối tính cả các hướng xoay và có chế độ cứu bàn, **gợi ý nước đi** sau 4 giây ngừng tay. Bot giống người thắng 30–61%. Mục 4.2, 4.5, 6.1 |
| (v0.12) Ô bảo vật có giới hạn, đầy phải bỏ món cũ mới thêm được | **v0.13:** ô bảo vật = 8 + 2 mỗi trùm đã hạ (8→20 ở hồi 7; RELIC_SLOTS/RELIC_GROW). Nhận món khi đầy: màn "Ô bảo vật đã đầy" chọn món để bỏ (mất hẳn) hoặc bỏ món mới; bỏ Kính Pha Lê trả lại 20 máu tối đa. Bảo vật từ sự kiện chờ trong S.relicQ, hiện màn đổi trước khi mở bản đồ. HUD vẽ tới 8 biểu tượng. Thử 6+1/trùm: sim smart 0–54% kể cả khi giảm quái 50% → bỏ. Độ khó mới: ACT3 HP 1,35 ATK 1,1; ACT4–7 HP 3,0/3,8/6,5/8,5, ATK 2,0/2,3/2,8/3,2. Sim 150 lượt K8: smart 88%, Lửa 93%, Băng 95%, Lá 95%, Vàng 85%; random (thẻ đầu, đầy thì giữ đồ cũ) 27% |
| (v0.11) Cần buff đặc hiệu theo màu để xây build, và đổi lựa chọn bằng vàng | **v0.12:** 13 bảo vật mới, gắn nhãn màu trên thẻ. Lửa: Giàn Hỏa Thiêu (+5% st mỗi ô Lửa), Than Xuyên Giáp (mỗi ô Lửa bỏ qua 1 giáp), Lõi Kenaz (hiếm, ô Lửa +3). Băng: Thành Băng (+1% st mỗi 2 Khiên, tối đa 25%), Hơi Thở Băng (≥7 ô Băng: quái chậm 1 lượt, 1 lần giữa hai đòn), Lõi Isa (hiếm, ô Băng +1 st, Khiên +15%). Lá: Hoa Nở Tràn (hồi thừa → Khiên), Dây Hút Sinh Lực (st = 2,5× máu hồi từ Lá), Lõi Berkano (hiếm, ô Lá +2 st; ≥5 ô Lá: +1 máu tối đa). Vàng: Bàn Tay Vàng (ô Vàng +1 st mỗi 15 vàng, tối đa +6), Lãi Phù Văn (thắng trận +10% vàng, tối đa 15), Lõi Fehu (hiếm, ô Vàng +4 st, +1 vàng). Không màu: Đục Khắc Sâu (Khắc Ấn +15). Lõi chỉ thức khi màu đó có tỷ lệ cao nhất (thẻ ghi ĐANG THỨC/ĐANG NGỦ). Tim Hỏa Ngục/Gương Băng/Rễ Cổ Thụ/Túi Rồng/Rương Tham Lam gắn màu. Bảo vật màu ra ×1,6 khi màu đó đang dẫn đầu, ×0,4 khi không; mỗi lần chọn luôn có ≥1 bảo vật không màu. Kháng màu: ô đó còn ½ sát thương (trước: về 1). Đổi lựa chọn ở mọi màn chọn bảo vật: 0,0,1,3,5,7,9,11… vàng, về 0 mỗi hồi (bỏ nút đổi 4 vàng cũ). Độ khó: ACT2/3 HP 1,1/1,4, ATK 1,0/1,15; ACT4–7 HP 4,0/5,4/10/13,5, ATK 2,3/2,7/3,4/3,9. Sim 150 lượt K8: build Lửa 85%, Băng 88%, Lá 88%, Vàng 79%, smart tự chọn build 79–87%, random (luôn chọn thẻ đầu, không đổi) 49% (v0.11 đo lại cùng bot: 64%) |
| (v0.10) Muốn thêm món, thêm tầng, có cốt truyện và thế giới | **v0.11:** tháp 7 hồi (42 ô). Hồi 6 Đài Thiên Văn Bão Sấm (Chiêm Tinh Sư Hồn, Chim Sấm, Thiên Thạch Sống; trùm Người Giữ Sao), hồi 7 Ngai Phù Văn Gốc (Chữ Lạc, Kẻ Tẩy Xóa, Bóng Người Leo; trùm cuối Kẻ Khắc Đầu Tiên); ACT6/7 HP ×8,0/10,5, ATK ×3,1/3,5; sim 200 lượt K8: random 77%, smart 83%, hồi 6–7 smart mất 22–28%/trận. 6 vật phẩm vĩnh viễn mới: Than Hồng (ô Lửa +1 st), Tinh Thể Băng (Khiên ô Băng +50%), Nhựa Cổ Thụ (hồi ô Lá +50%), Đồng Xu Cổ (ô Vàng +1 vàng), Chuỗi Hạt Nhịp (Combo +0.1/bậc), Huy Hiệu Thợ Săn (+15% st lên tinh anh/trùm); mỗi món có dòng truyện. Cốt truyện Văn Giới (STORY trong index.html): mở đầu (lượt đầu), thẻ mỗi hồi, lời thoại 7 trùm trước/sau trận, đoạn kết. Nhạc: battle_storm (DnB giao hưởng, Fa thứ 174), battle_void (fugue tân baroque, Sib thứ 138), boss_star (tối giản vũ trụ, Fa# thứ 132), boss_carver (thánh ca giao hưởng, Đô# thứ → trưởng 100). Pack 28,6 MB |
| (v0.9d) Nhạc v0.9 vẫn nhàm: 7 bài cùng giọng Rê, cùng motif Rune, cùng dàn nhạc | **v0.10 nhạc:** làm lại 7 bài, mỗi bài một thể loại, giọng, tempo riêng; giai điệu chính vào trong 3–6 s; Rune chỉ còn trích một lần mỗi bài. title: gamelan + dàn nhạc (Mi ngũ cung, 88 BPM). battle (hồi 1–2): jig Celtic (La Dorian, 112). battle_abyss: darksynth (Đô thứ, 116). battle_ice: dân vũ Bắc Âu 12/8 (Mi Dorian, 100). battle_forge: symphonic metal (Sol thứ → Sol trưởng, 152). boss_frost: tango × dàn dây (Si thứ hòa thanh, 116). boss_forge: orchestral metal (Mi thứ → Fa thứ khi nổi điên → Mi trưởng, 152). Tiếng SFX (hợp âm xóa hàng, chuông) đổi theo key của bài đang phát (music.json có key từng bài). Bản cũ ở audio_src/old_v09, ghi chú sáng tác ở audio_src/v10_out/README_v10_{A,B,C}.md |
| (v0.9c) Hiệu ứng vỡ theo màu chưa đủ wow | **v0.9d:** mỗi đoạn có 2 nhịp: (1) **sóng lan** từ chỗ đặt khối ra hai phía, ô nào bị sóng chạm mới bắt hiệu ứng (lửa: mồi lửa trắng chạy trước, dải nhiệt và tường lửa cao; băng: vết nứt zig-zag và gai băng mọc hai mép; lá: dây leo uốn lượn mọc lá; vàng: ngôi sao lóe chạy dọc), (2) **cú nổ kết** khi ô cuối của đoạn xong (rung màn, chớp màn theo màu, vòng sóng; lửa: quả cầu lửa + tàn lửa + khói; băng: vỡ vụn + tuyết rơi; lá: lốc lá và cánh hoa; vàng: mưa đồng xu + sao lấp lánh). Đoạn từ 5 ô trở lên có khựng hình 0,04 giây. Tia quét trắng chung dịu đi trên đường có màu áp đảo, bỏ tia lửa chung ở đường đó. Tiếng: phần dồn (theo sóng) + cú nổ có tiếng trầm (thump) đúng lúc nổ kết; đo offline: đỉnh khoảng −3 dB (tiếng xóa hàng cũ −7 dB), thân tiếng 0,5–1 giây to hơn khoảng 17 dB. Giới hạn hạt nâng 260 → 520 (máy mạnh), hiệu ứng nguyên tố được thêm 40% chỗ. Đo vẽ khung hình: 1,8–5,4 ms với khoảng 450 hạt |
| (v0.9b) Muốn mỗi màu khối có hiệu ứng vỡ riêng | **v0.9c:** mỗi đường bị xóa xét riêng: nếu một màu chiếm **từ 60%** số ô màu của đường thì cả đường (kể cả ô màu khác, ô Đá) vỡ theo hiệu ứng của màu đó; dưới 60% thì mỗi đoạn ô liền nhau cùng màu có hiệu ứng riêng. **Lửa:** bức tường lửa bốc lên, ô nóng đỏ rồi cháy đen, tàn tro bay. **Băng:** ô đóng băng trắng, phồng nhẹ rồi vỡ thành mảnh băng, hơi lạnh. **Lá:** ô xoay thu nhỏ, tan thành lá bay xoáy. **Vàng:** vệt sáng lướt qua ô rồi đồng xu bật tung. Mỗi màu một tiếng riêng (lửa bùng và lách tách, băng nứt và leng keng, lá xào xạc, đồng xu rơi), mỗi màu phát 1 lần mỗi lượt xóa. Tia quét của đường lấy màu áp đảo, đường trộn thì màu trắng |
| (v0.9) Người chơi muốn chỉ hồi máu khi qua tầng, không hồi sau mỗi trận | **v0.9b:** thắng trận thường và tinh anh **không hồi máu**; lên cấp chỉ tăng máu tối đa (+4), không cộng máu hiện tại; hạ trùm để sang tầng (hồi) mới thì **hồi đầy máu**. Nguồn hồi khác giữ nguyên: ô Lá, Bình Máu / Tiên Dược, Lửa trại, sự kiện. Đo 200 lượt K=8: thắng cả tháp 77% (random, trước 83%) / 97% (smart, trước 98%). Khối phù văn làm lại: phiến đá khắc chữ Rune Futhark thật (ᚲ Kenaz lửa, ᛁ Isa băng, ᛒ Berkano lá, ᚠ Fehu vàng, ᚺ Hagalaz đá, ᛜ Ingwaz trứng) |
| (v0.8c) UI hơi loạn; cần thêm tầng, nhạc và chủ đề mới; hiệu ứng nổ chưa "wao" như Block Blast | **v0.9:** (1) **UI:** bỏ nhãn chiêu trùng (chiêu đang chuẩn bị chỉ hiện ở bong bóng đòn đánh), tối đa 4 nhãn quái, nhãn nhạt hơn; bảo vật và "khay sau" nằm trong khung riêng; cửa hàng chia 3 thẻ (Vật phẩm / Bảo vật / Dịch vụ); balo dạng hàng gọn với nút Dùng/Bỏ bên phải; bản đồ có chú thích cổng. (2) **5 hồi, 30 tầng** (trước 3 hồi, 18 tầng): Hồi 4 Đèo Băng Vĩnh Cửu (Sói Tuyết, Hồn Băng, Khổng Lồ Tuyết; trùm Nữ Vương Băng Giá), Hồi 5 Lò Rèn Mặt Trời (Quỷ Lửa, Người Máy Đồng, Phượng Lửa; trùm cuối Thần Rèn Phù Văn), mỗi hồi một màu nền; quái mới chỉ dùng chiêu đã biết, không thêm luật. Hệ số: Hồi 4 máu ×3,2 công ×2,1; Hồi 5 máu ×4,2 công ×2,4 (máu cao, công vừa: trận dài hơn nhưng không bị đánh một phát mất nửa máu). Đo 200 lượt K=8: thắng cả tháp 83% (random) / 98% (smart); mỗi trận Hồi 4–5 mất 10–24% máu. (3) **Hiệu ứng kiểu Block Blast:** chữ khen nảy to có màu chuyển (TỐT LẮM! / TUYỆT VỜI! / XUẤT SẮC! / KHÔNG THỂ TIN NỔI!) tính theo số đường + combo + cộng hưởng + bùng nổ, kèm hợp âm chúc mừng; mỗi ô vỡ kêu một tiếng "pop" trong trẻo lên dần theo thang âm; giấy pháo màu khi đạt mức 3–4; **Sạch bàn** (xóa hết ô) +5 vàng và màn ăn mừng lớn nhất. (4) Nhạc mới: xem audio_src/README_music.md |
| (v0.8b) Người chơi muốn mạnh nhanh hơn qua đồ; trùm "vừa đau, vừa trâu, vừa có cơ chế khó" | **v0.8c:** 4 vật phẩm **vĩnh viễn** (Sách Phù Văn +1 cấp, Tim Khổng Lồ +12 máu tối đa, Đá Mài +10% sát thương, Giáp Phù Văn +8 Khiên đầu mỗi trận); trùm rơi 2 món vĩnh viễn, tinh anh 1 vĩnh viễn + 1 thường, trận thường 35% rơi đồ (30% trong số đó là vĩnh viễn), cửa hàng luôn bày 1 món vĩnh viễn (5 món tất cả). Trùm: công ×0,85, máu ×0,8 / 0,9 / 0,9, Nổi giận +1 (quái thường vẫn +2), Hút máu 3 + 2×Hồi (trước 4 + số tầng), Nện và Phun lửa của Chúa Tể 1/ô (trước 2). Đo bot K=8: trùm lấy 15–23% máu (trước 26–30%), tỷ lệ chết ở trùm ≈ 0–1%; thắng cả tháp 80–82% (random) / 98% (smart) |
| (v0.8) Sự kiện ít (5), cửa hàng chỉ bán bảo vật / bình máu / Ấn, không có đồ dùng chủ động | **v0.8b: Balo + 11 vật phẩm** (mục 4.14), cửa hàng bán 4 vật phẩm + nâng balo, **12 sự kiện**. Sửa lỗi: sự kiện mà mọi lựa chọn đều thiếu điều kiện từng làm kẹt người chơi, nay có nút "Rời đi" |
| (v0.7) Ba trùm dùng chung một bài nhạc | **v0.8: nhạc trùm riêng** (chủ âm Rê, −16 LUFS, chi tiết và blueprint trong audio_src/README_music.md): Golem "Đá tỉnh giấc" 96 BPM 7/8, Orchestral Rock + bộ gõ cơ khí; Nữ Hoàng Nhện "Điệu valse của tổ" 160 BPM 3/4, valse Art Pop + Electronic Rock; Chúa Tể A "Vực thẳm" 132 BPM 4/4–5/4–7/8, Cinematic + Progressive Rock, 4 đoạn màu nguyên tố; Chúa Tể B "Lời cuối" 80 BPM, bi tráng, phát khi trùm còn dưới 35% máu (kèm "VỰC THẲM GẦM LÊN"). Bài thiếu trong gói thì dùng nhạc trùm cũ |
| (v0.7) Quái thường quá mạnh, không thấy mình mạnh lên; máu thấp gặp tinh anh là hết hy vọng. Đo: hồi máu sau trận phải **bỏ bảo vật** (đánh đổi sức mạnh lấy máu), máu tối đa cố định 70, mỗi ô 1 sát thương suốt game; tinh anh Hồi 2–3 giết 16–28% lượt chơi kể cả khi vào gần đầy máu | **v0.8: Cấp Phù Văn** (mục 4.13): mỗi trận thắng +1 cấp (tinh anh, trùm +2); mỗi cấp +6% sát thương, +4 máu tối đa. Thắng trận hồi 12% máu (tinh anh 25%, trùm 40%). Tinh anh ×1,25 máu / ×1,05 công (trước ×1,35 / ×1,15), +2 cấp; bản đồ **không bao giờ ép** vào tinh anh; máu dưới 50% thì ô tinh anh đỏ và có cảnh báo. Hồi I quái đánh nhẹ hơn 15%; Hồi II–III tăng máu/công để đuổi kịp sức mạnh người chơi |
| (v0.7) Khối vẫn trông như nhựa, không hợp đánh quái; ăn hàng thiếu "đã" cả hình lẫn tiếng | **v0.7b:** khối thành **đá cổ khắc phù văn** (Cycles: đá có vân, vết nứt, mép sứt; phù văn khắc lõm, đáy phát sáng màu nguyên tố; Đá chắn xám xỉn không sáng; trứng nằm trong hốc đá). Ăn hàng: luồng sáng màu nguyên tố có lõi trắng xé ngang hàng, ô sáng rực trước khi vỡ, cả bàn lóe màu, sóng tròn, dừng hình 0,04 giây; xóa ≥2 đường hoặc combo ≥3 thêm tia sáng tỏa khắp bàn. Tiếng: đá nứt + tiếng thịch trầm mỗi đường, đá vụn rơi, phù văn bốc lên + hợp âm dâng, chuỗi nốt cũ; xóa lớn thêm tiếng nổ trầm và chuông lớn, nhạc tự nhỏ lại. Đo: xóa 1 đường to hơn ~2,6 dB, xóa lớn ~5 dB, đỉnh ≤ −2,8 dBFS |
| (v0.6) Trùm là hình vẽ 2D kiểu biểu tượng, khối có vệt bóng trắng như nhựa, nút cam phẳng, chưa có nhạc chủ đề | **v0.6b:** 3 trùm và 9 quái thường dựng 3D trong Blender (art_src/bosses.blend, monsters.blend; quái thường nhỏ hơn trùm trong khung); trùm (Golem đá rêu, Nhện Chúa, Chúa Tể Vực Thẳm) render thành ảnh; khối men sa-tanh không bóng; nút phiến khắc viền vàng; nhạc chủ đề mới (88 BPM, màn tiêu đề và bản đồ) và nhạc trùm mới (140 BPM, 40 ô, có đoạn lắng) dùng chung một motif Rê–La–Son–Fa–Mi |
| (v0.5) Tháp đi thẳng 12 tầng cố định: giữa các trận người chơi không phải quyết định gì | **v0.6: bản đồ có nhánh** mỗi Hồi (tham khảo chế độ chiến dịch của Dice Throne Digital): tự chọn đường qua trận, tinh anh, sự kiện, cửa hàng, lửa trại, rương; mỗi trận nằm sau một **cổng** đổi một luật. Mục 4.12 |
| (v0.4) Hình khối, hiệu ứng, âm thanh còn sơ sài | **v0.5:** khối đá quý render từ Blender, 12 quái có hình riêng, hệ hiệu ứng mới, âm thanh mới có bảng tín hiệu. Mục 9 |

---

## 1. Phân tích thị trường (cuối 2026)
- **Block puzzle có nhiều người chơi nhất:** *Block Blast!* là game mobile được tải nhiều nhất năm 2025 (khoảng 356 triệu lượt theo AppMagic) và đứng đầu bảng năm của Sensor Tower. Nhánh Block Puzzle còn tăng mạnh trong năm 2026.
- **Puzzle chiếm khoảng 44% doanh thu casual** (4,9 tỷ USD trong H1/2026). Match-3 thì đã bão hòa: trong H1/2026 chỉ 1 trên 120 game mới đạt 100 nghìn USD IAP mỗi tháng.
- **Hybrid-casual đang tăng**, và roguelite "nhẹ" đang lên trên mobile (*Dicero* của HABBY lọt top 150 doanh thu; Balatro cho thấy người chơi đại chúng thích build combo).

**Khoảng trống thị trường:** block puzzle có cực nhiều người chơi nhưng không có chiều sâu, nên người chơi ở lại không lâu và doanh thu mỗi người thấp. Ta giữ nguyên thao tác kéo khối quen thuộc để thu hút người chơi rẻ, và đặt toàn bộ chiều sâu vào **màu của khối**. Đây là thứ duy nhất người chơi phải học thêm.

---

## 2. Trụ cột thiết kế
1. **Học trong 5 giây, giỏi trong 50 giờ.** Thao tác không đổi so với block puzzle. Chiều sâu nằm ở màu, Ấn Nguyên Tố và bảo vật.
2. **Mọi quyết định đều có thông tin.** Người chơi luôn thấy trước sát thương, ý định của quái, màu của khay sau và tỷ lệ ra màu. Khối vẫn ngẫu nhiên, nhưng người chơi luôn có đủ thông tin để xử lý nó.
3. **Mỗi lượt leo là một bản build khác nhau.** Ấn Nguyên Tố, 20 bảo vật và quái có điểm yếu riêng ép người chơi thích nghi.
4. **Kỹ năng phải được đền đáp.** Đã kiểm chứng bằng bot ở mục 6: bot chơi khéo thắng gấp khoảng 5 lần bot chơi bừa.

---

## 3. Vòng lặp gameplay
```
MỖI LẦN ĐẶT (5–10 giây): Chọn khối (khay / ô Giữ / xoay) → chọn vị trí (xóa đường ngay, hay nuôi cụm màu?) → xem trước sát thương → đặt
MỖI TẦNG (1–2 phút):     Đọc điểm yếu và đặc tính của quái → đánh → Khắc ấn → chọn bảo vật
MỖI LƯỢT LEO (15–20 phút): 12 tầng, 3 Hồi, 3 Trùm. Build hình thành dần qua ấn và bảo vật
META (nhiều ngày):       Mở khóa, Pháp Sư, Ascension, Thử thách ngày
```

**Ba tầng quyết định** (đây là phần chiều sâu chính của game):
| Tầm | Câu hỏi người chơi phải tự trả lời |
|---|---|
| **Ngắn hạn** (từng lần đặt) | Xóa ngay để an toàn, hay đặt cạnh khối cùng màu để cụm to thêm rồi mới kích nổ? Xoay khối hướng nào để vừa xóa vừa chừa chỗ cho khay sau? |
| **Trung hạn** (từng khay, từng tầng) | Cất khối nào vào ô Giữ? Khay sau toàn Băng thì có nên để dành một đường cho nó? Quái yếu Lá, nên ưu tiên xóa khu vực màu xanh lá |
| **Dài hạn** (cả lượt leo) | Khắc ấn nghiêng về màu nào? Một màu (sát thương cao, phòng thủ yếu) hay hai màu (cân bằng)? Bảo vật nào hợp với tỷ lệ màu hiện tại? |

---

## 4. Cơ chế cốt lõi

### 4.1 Bàn, khối và nguyên tố
- Bàn **8×8**. Khay có **3 khối**, đặt hết thì rút khay mới. Có **37 hình dạng** khối.
- Mỗi khối mang 1 nguyên tố. Hiệu ứng tính trên **mỗi ô bị xóa**:

| Nguyên tố | Sát thương | Hiệu ứng phụ |
|---|---|---|
| 🔥 Lửa | 2 | — |
| 🧊 Băng | 1 | +1 Khiên × hệ số đường |
| 🌿 Lá | 1 | +0,5 Máu × hệ số đường |
| ⭐ Vàng | 1 | +1 Vàng |
| 🪨 Đá (do quái tạo ra) | 0 | Chỉ chiếm chỗ |

- Mỗi nguyên tố có **ký hiệu riêng** (giọt lửa, kim cương, lá, ngôi sao) để người mù màu vẫn chơi được.

### 4.2 Khối ngẫu nhiên và tỷ lệ màu
- Giống mọi game xếp hình, **mỗi khối là ngẫu nhiên hoàn toàn**: hình dạng theo trọng số (khối nhỏ ra nhiều hơn), màu theo **tỷ lệ màu** của người chơi. Không có túi, không xáo, không đếm khối.
- Tỷ lệ khởi đầu: mỗi màu 25%.
- Trên màn hình có **3 chấm màu báo trước màu của khay tiếp theo**. Chỉ báo màu, không báo hình dạng, nên người chơi lên kế hoạch được nhưng vẫn phải ứng biến.
- **Bộ chia khối có lợi (v0.5, nâng cấp v0.7).** Màu vẫn theo tỷ lệ màu và đúng như 3 chấm đã báo; chỉ **hình dạng** được chọn có nhìn bàn:
  1. Bàn được đọc thành 8 số nhị phân (mỗi hàng một số) nên một lần thử đặt chỉ tốn vài phép tính. Một lần chia mất khoảng **0,013 ms**.
  2. **Bàn càng chật, khối nhỏ (1–3 ô) càng dễ ra** (tối đa +120% trọng số), khối 5 ô trở lên giảm tới −75%. Bàn trống thì giữ nguyên trọng số gốc.
  3. Hình **không có chỗ nào để đặt** chỉ còn 8% trọng số.
  4. **Khối "cứu bàn":** với xác suất 30% + 50% × độ chật + 20% cho mỗi lượt không xóa được (sau lượt đầu), tối đa 95%, một trong ba khối được rút từ những hình **xóa được ít nhất 1 đường ngay bây giờ** (tính cả các hướng xoay). Khối này **ra sẵn đúng hướng** để xóa.
  5. **Chắc chắn có khối cứu** (nếu bàn cho phép) khi bàn đầy khoảng 60% trở lên, sau 2 lượt đặt không xóa được (để không mất Combo vì khay xấu), hoặc khi có bảo vật La Bàn Phù Văn.
  6. Thử tối đa 16 khay; khay đầu tiên **đặt được cả 3 khối theo một thứ tự và hướng xoay nào đó** (tìm theo chiều sâu, giới hạn 4.000 bước) được chọn. Không có khay nào như vậy thì **dựng khay từng khối một**, mỗi khối đặt vừa trên bàn mà khối trước để lại.
  7. Vì khối xoay tự do, bộ chia khối coi mỗi hình cùng các hướng xoay của nó là một "họ" (bảng `FAM`).
  - Tham số nằm trong bảng `DEAL` ở đầu code để chỉnh nhanh.
- Nút **?** mở bảng thông tin: tỷ lệ màu hiện tại, đặc tính quái và bảo vật đang có.

### 4.3 Khắc Ấn Nguyên Tố (sau mỗi tầng) ★ v0.3
Người chơi chọn **một**:
- **Ấn màu X:** +10 trọng số cho 1 trong 3 màu được đề nghị. Ví dụ Lửa từ 25% lên khoảng 29%. Thẻ chọn hiện luôn tỷ lệ trước và sau.
- **Xóa Ấn:** −10 trọng số cho một màu tùy chọn, tối thiểu 5 (màu đó không bao giờ biến mất hẳn).

Ngoài ra có dịch vụ **tốn vàng, không tính là lựa chọn**:
- **Tinh luyện:** +5 trọng số cho một màu tùy chọn, giá 5 vàng (2 vàng nếu có Đe Thợ Rèn). Nhờ đó **nguyên tố Vàng có giá trị chiến lược**.

**Vì sao chọn Ấn thay cho Túi khối (bản v0.2):**
- Bản chất của game xếp hình là *"khay nào ra thì xử lý khay đó"*. Túi khối làm game giống deckbuilder và phải thêm màn quản lý túi.
- Ấn chỉ **nghiêng xác suất**. Sau 11 tầng dồn hết vào một màu, màu đó đạt khoảng 70–85%, nhưng **không bao giờ là 100%**. Người chơi build một màu vẫn phải xử lý khối lạc màu.
- Chỉ 1 màn hình, 1 chạm. Không có màn xem túi hay chọn từng khối.

### 4.4 Cộng hưởng và Bùng nổ nguyên tố ★ mới
- **Cộng hưởng:** khi xóa đường, mọi **nhóm từ 4 ô cùng màu liền nhau** có chạm vào đường xóa sẽ **vỡ theo**. Các ô vỡ theo cũng gây hiệu ứng như ô bị xóa.
  - Mỗi nhóm cộng hưởng: hệ số +0,25, cộng thêm 0,05 cho mỗi ô vượt quá 4. Nhóm càng to thì càng mạnh.
- **Bùng nổ nguyên tố:** nếu nhóm cộng hưởng có **từ 8 ô trở lên**, nhóm đó kích hoạt hiệu ứng riêng của màu:

| Màu | Hiệu ứng bùng nổ |
|---|---|
| 🔥 Lửa | +2 sát thương cho mỗi ô trong nhóm (cộng sau hệ số) |
| 🧊 Băng | +1 Khiên cho mỗi ô trong nhóm |
| 🌿 Lá | +0,5 Máu cho mỗi ô trong nhóm |
| ⭐ Vàng | +0,5 Vàng cho mỗi ô trong nhóm |

- **Quyết định tạo ra:** *"Nên xóa đường bây giờ, hay đặt thêm 1 khối đỏ để cụm Lửa đủ 8 ô rồi mới kích nổ?"*. Nếu chờ thì quái có thể đánh trước, và bàn có thể bị đầy.
- Khi đang kéo khối, mọi ô sẽ vỡ (cả trong đường xóa lẫn vỡ theo do cộng hưởng) được **phát sáng**. Người chơi nhìn là biết trước kết quả.

### 4.5 Ô Giữ, Xoay tự do và Gợi ý ★ v0.7
- **Ô Giữ:** kéo khối vào ô GIỮ để dành, lấy ra dùng lúc nào cũng được.
- **Xoay tự do:** mỗi khối trong khay và ô Giữ có **nút ↻ nhỏ** ngay bên dưới; bấm nút (hoặc chạm nhẹ vào chính khối) để xoay 90°. Không giới hạn, không tốn gì. Khối chỉ vừa chỗ khi xoay thì nút ↻ của nó đỏ và nháy, dòng chữ trên khay nhắc bấm để xoay. (Bản đầu v0.7 có nhãn "↻ Chạm khối" ở giữa màn hình; người chơi tưởng là nút xoay, bấm vào chỉ ra một ô chữ che bàn, nên đã bỏ.)
  - Lý do bỏ lượt xoay (v0.4–v0.6): người chơi thử thấy vẫn quá khó. Đo bằng bot giống người, 1 lượt xoay mỗi tầng khiến người chơi trung bình chỉ thắng 6–14% và gặp Quá tải gần 1 lần mỗi lượt leo. Phần câu đố giờ nằm ở chọn chỗ và nuôi cụm màu, không ở việc bị kẹt hướng khối.
- **Gợi ý nước đi:** ngừng tay 4 giây thì bàn hiện viền vàng chỗ đặt xóa được nhiều đường nhất (ưu tiên chỗ không cần xoay), khối cần dùng sáng lên, kèm "↻ ×n" nếu phải xoay n lần. Chạm bất kỳ đâu là gợi ý tắt. Tắt hẳn trong bảng **?** → "Gợi ý nước đi". Không có nước xóa thì không gợi ý.
  - Lý do: đo cho thấy chỗ khó thật của người mới là **không nhìn ra chỗ đặt**, không phải thiếu khối tốt. Cho khay nào cũng có khối xóa được hàng cũng không làm bot giống người thắng thêm (mục 6.1).

### 4.6 Công thức sát thương
```
Cơ_bản  = Σ (sát thương mỗi ô theo nguyên tố, sau khi tính Điểm yếu / Kháng)
Hệ_số   = Hệ số đường + (Combo − 1) × 0,25 + Σ thưởng nhóm cộng hưởng + hệ số từ bảo vật
Sát thương = round(Cơ_bản × Hệ_số × (1 + 0,06 × (Cấp − 1)) × [nhân từ bảo vật] + Bùng nổ Lửa + [cộng thẳng từ bảo vật]) − Giáp
Hệ số đường: 1 đường ×1 · 2 ×1,5 · 3 ×2 · 4 ×2,5 · 5 ×3 · sau đó +0,5 mỗi đường
```
- **Combo:** mỗi lần đặt có xóa thì combo +1. Đặt 3 khối liên tiếp không xóa được gì thì mất combo.
- **Xem trước:** khi đang kéo, thanh máu quái hiện phần máu sắp mất kèm số sát thương, và hiện ☠ nếu đòn đó đủ để kết liễu.

### 4.7 Quái: Điểm yếu, Kháng, Giáp ★ mới
| Thuộc tính | Hiệu ứng | Ý đồ thiết kế |
|---|---|---|
| **Yếu X** | Ô X gây thêm +2 sát thương | Thưởng cho người chơi biết thích nghi. Cho Băng và Lá vai trò tấn công |
| **Kháng X** | Ô X chỉ gây 1 sát thương (mất mọi phần thưởng) | Làm build một màu yếu đi **nhưng không tắc hẳn**, vì sát thương gốc vẫn còn |
| **Giáp N** | Mỗi lần xóa bị trừ N sát thương | Buộc người chơi dồn thành đòn lớn (nhiều đường, cộng hưởng) thay vì xóa lẻ tẻ |
| **Hút máu / Nổi giận** | Giữ nguyên như v0.1 | Gây áp lực về thời gian |
| **Chiêu bàn cờ** | Xem mục 4.7b (thay cho Ném đá ngẫu nhiên và Nguyền của v0.1–0.3) | Mỗi quái là một câu đố riêng |
| **Đổi pha** (chỉ Trùm cuối) | Điểm yếu xoay vòng Lửa → Băng → Lá → Vàng sau mỗi đòn đánh | Bài kiểm tra cuối cùng: tỷ lệ màu đa dạng, hay chọn đúng thời điểm ra đòn |

Thuộc tính của quái hiện thành **nhãn bên trái quái**, chạm vào để xem giải thích. Ngoại hình cũng thể hiện: quái có giáp được vẽ thêm vành giáp.

### 4.7b Chiêu bàn cờ báo trước ★ v0.4
**Vấn đề:** đến v0.3, mọi con quái chỉ đếm lượt rồi đánh. Cách xếp khối tối ưu giống hệt nhau với mọi quái, nên khác biệt chỉ nằm ở con số.

**Giải pháp:** mỗi quái có một hoặc vài **chiêu nhắm vào bàn cờ**. Ngay sau mỗi đòn, quái chọn mục tiêu cho đòn kế và **vẽ nó lên bàn trong suốt cả chu kỳ đếm ngược** (vùng đỏ, dấu ✕, trứng mờ). Bong bóng ý định cạnh quái ghi rõ tên chiêu và vị trí, ví dụ "🔨 Nện cột 5". Khi còn 1 lượt, vùng nhắm nhấp nháy nhanh hơn. Người chơi luôn có từ 3 đến 4 lượt để phản ứng.

| Chiêu | Khi quái đánh | Cách khắc chế | Quái dùng |
|---|---|---|---|
| 🪨 **Ném đá** | Các ô trống có dấu ✕ hóa Đá | Đặt khối lên ô có dấu trước | Nhện Đá (3), Thằn Lằn Đá (3), Golem (4), Nữ Hoàng (4), Chúa Tể (4) |
| 🥚 **Đẻ trứng** | Đặt Trứng vào ô có dấu. Trứng là ô chiếm chỗ, nở sau 2 đòn. *Bào tử:* phủ Đá ra 4 ô xung quanh. *Ổ máu:* quái hồi 15% máu | Đặt khối lên ô đó để chặn, hoặc xóa đường qua Trứng: **+3 💰** | Slime Rêu (bào tử), Dơi Máu (ổ máu), Nữ Hoàng (bào tử) |
| 🔨 **Nện** | Đập vỡ mọi ô màu trên hàng hoặc cột bị nhắm. Mỗi ô cộng thêm sát thương vào đòn (+1 ở Hồi I, +2 ở Hồi III) | Xóa hoặc để trống đường đó trước khi quái đánh | Golem, Hiệp Sĩ Rỗng, Chúa Tể |
| 👁 **Ánh nhìn** | Mọi ô màu trên đường bị nhắm hóa Đá | Xóa đường đó trước | Mắt Vực, Chúa Tể |
| 🔥 **Phun lửa** | Đốt mọi ô màu trên đường, +1 hoặc +2 sát thương mỗi ô. **Ô Băng không cháy** | Xóa đường đó, hoặc để Băng nằm sẵn trên đó | Rồng Con, Chúa Tể |
| 👻 **Ấn Hồn** (bị động) | Một ô trên bàn mang Ấn. Lần xóa có hàng hoặc cột đi qua Ấn: sát thương **×1,3**. Trượt: chỉ **×0,7**. Ấn đổi chỗ khi bị trúng và sau mỗi đòn của quái | Nhắm đường xóa qua Ấn | Bóng Ma |

**Quy tắc chọn mục tiêu:**
- Chiêu nhắm đường chọn ngẫu nhiên trong **4 đường đang có nhiều ô của người chơi nhất**. Mối đe dọa vì thế luôn có thật, nhưng vẫn khó đoán trước.
- Chiêu nhắm ô chọn các ô đang trống.
- Mục tiêu **không đổi** trong suốt chu kỳ. Nếu người chơi đã dọn đường đó, đòn đánh "trượt", và game hiện chữ xanh "Nện trượt!" hoặc "Đã chặn hết đá!" để thưởng cảm giác né thành công.
- Ô hóa Đá hoặc Trứng làm đầy một đường thì đường đó tự biến mất, không gây sát thương. Quái không bao giờ giúp người chơi ra đòn.

**Vì sao đây là chiều sâu thật:** mỗi lượt người chơi phải cân giữa *dồn sát thương* (xếp cụm, chờ đường lớn) và *phòng thủ bàn cờ* (dọn đường bị nhắm, lấp ô có dấu). Con số đúng ở mỗi quái khác nhau:
- Golem cấm để một cột quá đầy.
- Bóng Ma bắt người chơi đi đường vòng qua Ấn.
- Rồng Con biến Băng thành lá chắn vật lý.
- Trùm cuối xoay vòng 4 chiêu, nên mỗi chu kỳ là một câu đố khác.

**Kiểm chứng:** cùng một bot giỏi, cho đọc chiêu (trừ điểm những nước để ô của mình nằm trên vùng bị nhắm, cộng điểm khi chặn ô có dấu) thì thắng **35% so với 20%** khi không đọc, ở cùng độ khó. Đọc chiêu là kỹ năng thật, không phải trang trí.

**Hướng phát triển:** thêm chiêu *Khóa cột* (không đặt được trong 1 chu kỳ), *Đẩy hàng* (dồn khối sang một bên), *Đổi màu* (đổi 1 màu trên một đường). Thêm bảo vật tương tác với chiêu, ví dụ "Né được chiêu: +1 hệ số" hoặc "Đập trứng hồi 5 máu".

### 4.8 Cấu trúc tháp và chỉ số (đã cân bằng)
Chỉ số dưới đây là **chỉ số thực tế trong game**, đã nhân hệ số độ khó (máu ×1,85 với Hồi I còn ×0,8; sát thương ×1,4). Quái thường mạnh dần trong mỗi Hồi.

| Hồi | Quái | Máu | ⚔ / lượt | Đặc điểm |
|---|---|---|---|---|
| **I – Hầm Ngầm** (tầng 1–3) | Chuột Hầm | 80 | 10 / 4 | — |
| | Slime Rêu | 95 | 7 / 3 | 🥚 Trứng bào tử |
| | Nhện Đá | 104 | 11 / 4 | 🪨 Ném đá 3 |
| **Trùm 1** (tầng 4) | **Golem Phù Văn** | 237 | 15 / 4 | 🔨 Nện (+1/ô) ↔ 🪨 Ném đá 4, Nổi giận, **Yếu 🌿** |
| **II – Rừng Tơ** (tầng 5–7) | Dơi Máu | 222 | 13 / 3 | 🥚 Ổ máu, Yếu 🔥 |
| | Bóng Ma | 229 | 17 / 4 | 👻 Ấn Hồn, Yếu 🌿, **Kháng 🔥** |
| | Thằn Lằn Đá | 266 | 15 / 4 | 🪨 Ném đá 3, Giáp 4, Yếu 🧊 |
| **Trùm 2** (tầng 8) | **Nữ Hoàng Nhện** | 592 | 21 / 4 | 🥚 Trứng bào tử ↔ 🪨 Ném đá 4, Hút máu, Giáp 4, Yếu 🔥 |
| **III – Vực Thẳm** (tầng 9–11) | Hiệp Sĩ Rỗng | 400 | 22 / 4 | 🔨 Nện (+2/ô), Nổi giận, **Giáp 8**, Yếu ⭐ |
| | Mắt Vực | 370 | 20 / 3 | 👁 Ánh nhìn, Yếu 🧊, Kháng 🌿 |
| | Rồng Con | 459 | 22 / 4 | 🔥 Phun lửa (+1/ô), Yếu 🧊, Kháng 🔥 |
| **Trùm cuối** (tầng 12) | **Chúa Tể Vực Thẳm** | 977 | 28 / 4 | Xoay vòng 🔨 → 👁 → 🔥 → 🪨, Nổi giận, Giáp 6, **Đổi pha** |

- Sau mỗi trận được vàng, lên cấp và hồi máu (mục 4.13).
- **Quá tải** (không còn khối nào đặt được, kể cả khi xoay): mất 12% máu tối đa, 3 hàng đầy nhất bị phá, rút khay mới, mất combo.

### 4.9 Phần thưởng sau mỗi tầng
1. **Khắc Ấn Nguyên Tố** (mục 4.3).
2. **Chọn 1 trong 3 bảo vật**. Có thể đổi lựa chọn (4 vàng), mua bình máu (+20, giá 8 vàng), hoặc **Nghỉ ngơi** (hồi 30% máu, bỏ bảo vật).

### 4.10 Bảo vật (20)
| | Tên | Hiệu ứng | Độ hiếm | Hướng build |
|---|---|---|---|---|
| 🔥 | Tim Hỏa Ngục | Ô Lửa +1 sát thương | Thường | Lửa |
| 🧊 | Gương Băng | Khiên ×2, không bị giảm sau đòn | Thường | Băng / Rùa |
| 🌿 | Rễ Cổ Thụ | Hồi máu ×2 | Thường | Lá |
| 💰 | Túi Rồng | Vàng ×2, +3 vàng mỗi tầng | Thường | Kinh tế / Tinh luyện |
| ⏳ | Đồng Hồ Cát | Quái đánh chậm 1 lượt | Thường | Phòng thủ / Nuôi cụm |
| 🦇 | Nanh Huyết | Hồi 1 máu mỗi 8 sát thương | Thường | Hút máu (cứu build một màu Lửa) |
| 🪨 | Thợ Đá | Ô Đá bị xóa gây 4 sát thương | Thường | Khắc chế Ném đá / Ánh nhìn / Trứng |
| 🧭 | La Bàn Phù Văn | Mỗi khay luôn có ít nhất 1 khối xóa được hàng (nếu bàn cho phép) | Thường | Kiểm soát bàn |
| ⚒️ | Đe Thợ Rèn | Tinh luyện ấn chỉ tốn 2 vàng | Thường | Build một màu |
| ⚡ | Tiên Phát | Lần xóa đầu mỗi tầng ×3 | Thường | Bùng nổ |
| 🌱 | Hạt Sinh Mệnh | +15 máu tối đa, hồi đầy | Thường | Có hiệu lực ngay |
| 🔔 | Chuông Vang | Mỗi bậc combo +0,5 | Hiếm | Combo |
| 💥 | Đại Pháo | Xóa từ 3 đường: +25 sát thương | Hiếm | Xóa nhiều đường |
| 🎨 | Thuần Sắc | Đường có từ 6/8 ô cùng màu: hệ số +1. Lần xóa chỉ một màu: ×1,5 | Hiếm | **Một màu** |
| 🔮 | Kính Pha Lê | Sát thương ×1,5, máu tối đa −20 | Hiếm | Đánh đổi rủi ro |
| 🌈 | Lăng Kính | Mỗi màu khác nhau trong lần xóa: hệ số +0,3 | Hiếm | **Đa sắc** (đối lập Thuần Sắc) |
| 🌵 | Giáp Gai | Phản gấp đôi lượng khiên đã chặn | Hiếm | Băng / Rùa |
| 💎 | Tim Cộng Hưởng | Cộng hưởng từ nhóm 3 ô, mỗi nhóm +0,5 | Hiếm | Cộng hưởng |
| ♨️ | Hơi Nước | Lần xóa có cả Lửa và Băng: hệ số +1 | Hiếm | **Hai màu Lửa + Băng** |
| 👑 | Rương Tham Lam | Sát thương +1% cho mỗi vàng đang giữ | Hiếm | Tích vàng (mâu thuẫn với nhu cầu Tinh luyện) |

### 4.11 Các lối build (archetype) đã kiểm chứng
| Lối build | Tỷ lệ màu | Bảo vật chủ chốt | Điểm mạnh / Điểm yếu |
|---|---|---|---|
| **Lửa + Băng** | Khoảng 70% Lửa, 30% Băng | Hơi Nước, Tim Hỏa Ngục, Giáp Gai | Cân bằng nhất. Khi gặp quái Kháng 🔥, phần Băng vẫn gây sát thương bình thường |
| **Một màu Lửa** | Gần như 100% Lửa | Thuần Sắc, Nanh Huyết, Kính Pha Lê | Sát thương bùng nổ rất cao. Rất yếu trước Bóng Ma / Rồng Con, phải dựa vào hút máu để sống |
| **Rùa Băng** | Nhiều Băng | Gương Băng, Giáp Gai, Đồng Hồ Cát | Phần lớn sát thương đến từ phản đòn. Rất yếu trước quái có Giáp |
| **Đa sắc** | Giữ đều 4 màu | Lăng Kính, Tim Cộng Hưởng | Luôn có màu khắc chế điểm yếu. Hợp với Trùm cuối đổi pha |
| **Kinh tế** | Nhiều Vàng | Túi Rồng, Rương Tham Lam, Đe Thợ Rèn | Yếu ở đầu lượt leo, rất mạnh về cuối. Phải chọn giữa tiêu vàng để tinh luyện và giữ vàng để tăng sát thương |

---

### 4.12 Bản đồ tháp ★ v0.6
- **Cấu trúc:** 3 Hồi (Tầng Hầm Đá, Hang Nhện, Vực Thẳm). Mỗi Hồi là một bản đồ 5 hàng × tối đa 4 cột, rồi tới Trùm. Một lượt leo đi qua 18 ô.
- **Sinh bản đồ:** 3 đường đi từ đáy lên, mỗi bước lệch trái, giữ nguyên hoặc lệch phải; chỗ các đường gặp nhau là ngã ba. Hàng đầu luôn là trận đánh. Hàng sát Trùm là Lửa trại (70%) hoặc Cửa hàng. Ba hàng giữa rút theo trọng số: trận 45, tinh anh 16 (từ hàng 3), sự kiện 22, cửa hàng 8, rương 9.
- **Thấy trước để chọn:** chạm một ô để xem loại ô, quái là ai (điểm yếu, kháng, giáp, chiêu) và cổng của trận, rồi bấm Đi tới.

| Ô | Tác dụng |
|---|---|
| ⚔ Trận đánh | Như trước: thắng nhận vàng (6 + 3×Hồi + hàng), rồi Ấn và bảo vật |
| 💀 Tinh anh | Quái +35% máu, +15% công. Thưởng: +8 vàng, lựa chọn bảo vật chắc chắn có 1 món hiếm |
| ❓ Sự kiện | 5 sự kiện, mỗi cái 2 lựa chọn: Suối Phù Văn, Tượng Cổ, Lữ Khách, Rương Bị Nguyền, Bàn Thờ Nguyên Tố |
| 🛒 Cửa hàng | 3 bảo vật (12 vàng, hiếm 18), bình máu +20 (8), Ấn +10 một màu (6) |
| 🔥 Lửa trại | Hồi 30% máu tối đa, hoặc khắc Ấn +10 miễn phí |
| 🎁 Rương | Chọn 1 trong 3 bảo vật, +5 vàng |
| 👑 Trùm | Hạ để sang Hồi mới, hồi 40% máu |

**Cổng** (mỗi trận từ hàng 2 trở đi; "Cổng thường" chiếm khoảng 3/10):
| Cổng | Luật trong trận |
|---|---|
| 🌋 Núi Lửa | Ô Lửa +1 sát thương, quái +20% công |
| 🏝 Bờ Ngọc | Vào trận với 10 Khiên |
| 🌀 Hẻm Hư Không | Combo giữ được 5 lượt đặt khối thay vì 3 |
| 🌳 Rừng Cổ | Ô Lá hồi gấp đôi, quái +15% máu |
| ⛏ Mỏ Vàng | Ô Vàng cho gấp đôi vàng, bàn có sẵn 5 ô Đá |
| 🌫 Sương Mù | Không thấy trước màu khay sau, thắng +8 vàng |
| ❄ Đèo Băng | Quái đánh chậm hơn 1 lượt, +25% máu |
- Cổng hiện thành nhãn vàng trong trận (chạm để đọc) và có bong bóng giải thích lần đầu.

### 4.13 Cấp Phù Văn và hồi máu sau trận ★ v0.8
- **Vì sao:** trước v0.8 người chơi không có chỉ số nào tăng theo thời gian; muốn hồi máu thì phải bỏ bảo vật. Quái thì tăng máu gấp 5 lần qua 3 Hồi, nên càng leo càng thấy mình yếu đi.
- **Cấp:** bắt đầu Cấp 1. Thắng trận thường +1, tinh anh +2, trùm +2 (một lượt thắng trọn khoảng Cấp 18–20). Mỗi cấp: **+6% sát thương** (nhân vào mọi đòn, có trong xem trước sát thương) và **+4 máu tối đa** (hồi luôn 4 máu).
- **Hồi máu sau trận:** thường 12%, tinh anh 25%, trùm 40% máu tối đa. Lựa chọn "Nghỉ ngơi (bỏ bảo vật)" vẫn còn cho lúc quá nguy.
- **Hiển thị:** thanh máu ghi "❤ 60/94 · Cấp 7"; đầu bản đồ ghi cấp; màn hình sau trận ghi "⬆ Lên cấp N · ⚔ sát thương +X% · ❤ tối đa Y · hồi Z ❤" kèm âm thanh lên cấp.
- **Tinh anh công bằng:** ×1,25 máu, ×1,05 công; bản đồ luôn có đường khác (nếu mọi lối đi tiếp đều là tinh anh thì thêm một lối sang ô thường bên cạnh, không có thì đổi thành trận thường; kiểm tra 2000 bản đồ: 0 chỗ bị ép). Máu dưới 50%: ô tinh anh viền đỏ, thẻ ô có cảnh báo và gợi ý đi Lửa trại / mua bình máu.
- **Chỉ số quái theo Hồi** (nhân thêm vào ×2,25 máu / ×1,65 công): máu ×0,8 / ×1,2 / ×1,55; công ×0,85 / ×1,05 / ×1,25.

### 4.14 Balo và vật phẩm ★ v0.8b
- **Giới hạn theo cân nặng:** sức chứa 6 lúc đầu; nâng ở Cửa hàng (+3, 15 vàng, mỗi cửa hàng 1 lần) hoặc sự kiện Lò Rèn (+2, 8 vàng); tối đa 12. Chọn cân nặng thay vì số lượng để có đánh đổi: 1 món mạnh nặng 2 hay 2 món nhẹ.
- **Dùng:** nút 🎒 cạnh nút ? trong trận (số trên nút là số món đang mang), hoặc nút Balo trên bản đồ / cửa hàng. Dùng đồ **không tốn lượt đặt khối**; không mở được lúc quái đang đánh. Đồ hồi máu dùng được cả ngoài trận.
- **Nguồn:** bắt đầu với 1 Bình Máu; tinh anh chắc chắn rơi 1 món; trận thường 25% rơi 1 món; Rương báu +1 món; Cửa hàng bán 4 món (luôn có Bình Máu); nhiều sự kiện cho đồ. Balo đầy thì hiện màn "Balo đầy": bỏ bớt đồ cũ hoặc để lại đồ mới.

| Vật phẩm | Nặng | Giá | Tác dụng |
|---|---|---|---|
| 🧪 Bình Máu | 1 | 8 | Hồi 20 máu (dùng cả ngoài trận) |
| ⚗️ Tiên Dược | 2 | 16 | Hồi 45% máu tối đa (dùng cả ngoài trận) |
| 🛡 Thuốc Khiên | 1 | 7 | +15 Khiên |
| 💣 Bom Lửa | 2 | 12 | 15% máu tối đa của quái (ít nhất 20), xuyên Giáp |
| ⏳ Cát Ngưng Đọng | 1 | 9 | Quái đánh chậm thêm 2 lượt |
| ⛏ Đục Phù Văn | 1 | 8 | Phá mọi ô Đá và Trứng |
| 📜 Cuộn Quét | 2 | 10 | Xóa hàng và cột đầy nhất (không gây sát thương) |
| 🎲 Túi Đổi Khối | 1 | 6 | Rút lại cả khay |
| 🍷 Rượu Cuồng Nộ | 1 | 10 | Lần xóa kế tiếp ×2 sát thương (có trong xem trước) |
| 🪶 Lông Vũ Né | 1 | 9 | Né trọn đòn kế tiếp, kể cả chiêu |
| 💠 Viên Phù Văn | 1 | 6 | Khối 1 ô màu tự chọn vào ô Giữ |
| 📕 Sách Phù Văn ★ | 1 | 14 | Vĩnh viễn: +1 cấp |
| ❤️ Tim Khổng Lồ ★ | 1 | 12 | Vĩnh viễn: +12 máu tối đa |
| 🗡 Đá Mài Phù Văn ★ | 1 | 14 | Vĩnh viễn: +10% sát thương (cộng dồn) |
| 🔰 Giáp Phù Văn ★ | 1 | 12 | Vĩnh viễn: +8 Khiên đầu mỗi trận (cộng dồn) |

- **Sự kiện (12):** Suối Phù Văn, Tượng Cổ, Lữ Khách, Rương Bị Nguyền, Bàn Thờ Nguyên Tố, Con Bạc Xương (cược vàng / cược máu lấy đồ), Nhà Giả Kim (mua Tiên Dược / đổi đồ lấy bảo vật), Giếng Ước (hồi đầy / đổi bảo vật lấy bảo vật hiếm), Xác Lữ Khách (lục túi 2 món nhưng có thể bị cắn / chôn cất +máu tối đa), Lò Rèn Bỏ Hoang (nâng balo / đổi máu lấy cấp), Linh Hồn Lạc Lối (+1 cấp / +10 máu tối đa nhưng xáo tỷ lệ màu), Hang Rồng Ngủ (trộm vàng có rủi ro / lấy Bom).
- **Đo (300 lượt, bot K=8 có luật dùng đồ đơn giản):** không có đồ 59% / 87% → có đồ 61% / 94% (random / smart). Balo giúp vừa phải, không phá cân bằng.

## 5. Trải nghiệm người chơi (UX) và cảm giác chơi
- **Bố cục dọc, chơi một tay:**
  - Trên cùng: quái, nhãn đặc tính bên trái, ý định đánh bên phải.
  - Giữa: thanh máu và khiên, hàng bảo vật, chấm báo khay sau, nút ?.
  - Dưới: bàn 8×8, khay 3 khối và ô GIỮ trong tầm ngón cái.
- **Khi kéo bằng ngón tay, khối nổi lên trên ngón.** Thả vào ô Giữ được nhận diện theo vị trí khối, không theo ngón tay, để tránh cất nhầm khi đặt vào góc dưới bên phải bàn.
- **Thả khối dễ:** thả lệch tới nửa ô vẫn vào chỗ trống gần nhất. Thả hỏng thì khối bay về khay.
- **Phản hồi khi xóa:** ô trên đường vỡ lần lượt từ chỗ vừa đặt ra ngoài, lóe trắng rồi vỡ thành mảnh của chính khối đó; một vệt sáng quét dọc đường; mỗi ô bắn một tia sáng bay tới nơi nhận (quái, Khiên, máu, vàng). Quái chỉ mất máu **khi tia sáng chạm tới**. Đòn từ 20 có khựng hình ngắn, từ 40 thêm lóe trắng màn hình.

### 5.1 Cách dạy luật (v0.5)
| Lớp | Nội dung |
|---|---|
| Màn tiêu đề | 3 bước (Xếp khối → Tung phép → Leo tháp) và 4 ô màu kèm một dòng tác dụng. Không còn đoạn chữ dài |
| Màn **Cách chơi** (nút ở tiêu đề và trong bảng **?**) | 8 trang, mỗi trang một hình động lặp 3 giây và 2–3 câu: xóa đường → đánh quái; 4 màu; quái đếm ngược; chiêu hiện trên bàn; Cộng hưởng; Combo và nhiều đường; Giữ và Xoay; sau mỗi tầng và Quá tải |
| Nước đi đầu tiên (chỉ lượt leo đầu tiên của người chơi mới) | Hàng cuối đã có 6 ô, khay có đúng khối 2 ô lấp nốt. Bàn tay mờ diễn mẫu, chỉ thả được vào đúng chỗ đó. Xóa xong có 2 bong bóng giải thích sát thương và bộ đếm của quái |
| Bong bóng gợi ý | Hiện **một cái một lúc**, có vòng vàng chỉ đúng chỗ, mỗi khái niệm chỉ một lần (lưu trong máy, bật lại được trong bảng **?**). Tự tắt sau 9 giây hoặc khi chạm màn hình |
| Chạm để đọc | Chạm nhãn quái, bảo vật, ô đòn đánh của quái để đọc chi tiết |

### 5.2 Bảng kiểm từng luật
| Luật | Biết luật qua đâu | Lúc nào đang có hiệu lực | Phải làm gì ngay | Cảnh báo trước khi bị phạt | Sau khi bị phạt biết vì sao |
|---|---|---|---|---|---|
| Xóa đường = đánh | Nước đi hướng dẫn, trang 1 | Luôn | Khi kéo: ô sẽ vỡ sáng lên, thanh máu quái hiện phần vàng sẽ mất và số `−N` | — | — |
| Màu: Băng/Lá/Vàng | Tiêu đề, trang 2 | Luôn | Khi kéo: `+N` hiện trên ô Khiên, thanh máu, số vàng | — | — |
| Quái đếm ngược | Bong bóng sau nước đầu, trang 3 | Luôn | Chấm vàng + dòng "Đánh sau N lượt đặt khối" | Còn 1 chấm: khung chuyển đỏ, chữ "Đặt 1 khối nữa là bị đánh!", hào quang đỏ quanh quái, âm báo riêng, bong bóng lần đầu | Vết cào qua thanh máu, số `−N ❤`, viền đỏ màn hình |
| Chiêu bàn cờ | Bong bóng lần đầu gặp mỗi chiêu, trang 4 | Từ lúc quái lên kế hoạch | Vùng đỏ/tím hoặc dấu ✕ trên bàn, các khối sẽ bị trúng có viền trắng, ô đòn cộng thêm `+N` | Như trên | "NÉ ĐẸP!" nếu né được, hoặc "N ô vỡ: +N sát thương" |
| Khiên hao một nửa | Bong bóng lần đầu bị hao | Sau mỗi đòn của quái | — | — | "Khiên hao −N" dưới ô Khiên |
| Combo | Bong bóng ở combo 2, trang 6 | Từ lần xóa đầu | "COMBO ×N" + 3 vạch cam = số lượt đặt còn lại để xóa tiếp; viền bàn cam khi combo ≥ 2 | Vạch giảm dần | Chữ "Mất Combo" |
| Cộng hưởng | Bong bóng khi lần đầu có nhóm đủ lớn, trang 5 | Khi có nhóm ≥ 4 ô cùng màu | Nhóm có **viền sáng** trên bàn | — | Chữ "✦ Cộng hưởng" tại nhóm |
| Ấn Hồn (Bóng Ma) | Bong bóng đầu trận | Cả trận | Ô 👻 ghi "×1,3", hàng và cột của nó tô tím | — | "Trúng Ấn ×1,3" hoặc "Trượt Ấn ×0,7" |
| Trứng | Bong bóng khi trứng rơi | Khi có trứng | Số đòn còn lại trên trứng, chuyển đỏ khi còn 1 | Số đỏ | "Trứng nở: phủ Đá / quái hồi +N" |
| Quá tải | Trang 8, bong bóng lần đầu | Khi không khối nào đặt được | Khối không đặt được bị mờ; khối xoay được thì có ↻ nhấp nháy | Viền bàn đỏ nhấp nháy + dòng "Bàn sắp đầy" khi chỉ còn ≤ 1 khối đặt được hoặc bàn ≥ 46 ô | Băng rôn "QUÁ TẢI!" kèm lý do và mức phạt |
| Điểm yếu / Kháng / Giáp | Bong bóng đầu trận, nhãn chạm được | Cả trận | Nhãn bên trái | — | "TRÚNG ĐIỂM YẾU!", "Bị kháng", "Giáp −N" khi đòn trúng |

**Mật độ chữ:** lúc chơi bình thường có tối đa 5 khối chữ (tầng/vàng, nhãn quái, ô đòn, tên quái, một dòng gợi ý trên khay). Bong bóng gợi ý chỉ một cái một lúc.

---

## 6. Cân bằng: kiểm chứng bằng mô phỏng
`tools/sim.js` chạy **đúng logic của game** (đọc thẳng từ `index.html`) không cần giao diện. Khoảng 1.000 lượt leo mất dưới 15 giây. Có 6 bot đại diện cho 6 kiểu người chơi:

| Bot | Cách chơi |
|---|---|
| `random` | Ưu tiên xóa đường và đặt sát cạnh. Khắc ấn ngẫu nhiên, chọn bảo vật ngẫu nhiên. Đại diện **người chơi mới** |
| `none` | Như `random` nhưng không bao giờ khắc ấn |
| `duo` / `mono` | Đặt khối như `random`, nhưng khắc ấn theo hướng Lửa + Băng hoặc chỉ Lửa |
| `smart` | Đánh giá sát thương, khiên và máu từ hàm tính kết quả của game. Thưởng cho việc đặt cạnh khối cùng màu. Dùng ô Giữ, xoay khối tự do. Build Lửa + Băng, chọn bảo vật theo thứ tự ưu tiên. Đại diện **người chơi giỏi** |
| `smartmono` | Như `smart` nhưng build một màu Lửa, ưu tiên Nanh Huyết và Thuần Sắc |

Từ v0.7 mọi bot thử cả 4 hướng xoay của từng khối. Tham số thứ 6 là `K`: `1` là luôn chọn nước tốt nhất, `K` > 1 là chọn ngẫu nhiên trong K nước khá nhất, mô phỏng **người thật không nhìn ra hết nước hay**. `K = 8` dùng làm "người chơi trung bình", `K = 16` là "người mới". Ví dụ: `node tools/sim.js 300 smart 2.25 1.65 1 8`.

Từ v0.4, hai bot `smart` **đọc chiêu báo trước**: trừ điểm nước đi để lại ô trên đường bị nhắm, thưởng khi chặn ô có dấu hoặc đập trứng. Tham số thứ 5 của `sim.js` (`0`) tắt khả năng này để đo giá trị của việc đọc chiêu. Kết quả còn có mục `deaths` (thua ở quái nào), dùng để tìm quái quá mạnh.

### 6.1 Diễn biến các vòng cân bằng
| Phiên bản | random | duo | mono | smart | smartmono | Nhận xét |
|---|---|---|---|---|---|---|
| v0.2 mới thêm Cộng hưởng (độ khó ×1) | 77% | — | — | 52%* | — | Cộng hưởng làm game quá dễ |
| Độ khó ×1,5 / ×1,25 | 30% | 31% | **3%** | 70% | — | Build một màu là **bẫy**: hết khiên và máu, cụm lớn lại cho hệ số thấp |
| + thưởng theo kích thước cụm | 30% | 53% | 10% | 81% | 18% | Vẫn yếu |
| + **Bùng nổ nguyên tố** + Thuần Sắc ×1,5 (độ khó ×1,8 / ×1,4) | 21% | 48% | 19% | 82% | **71%** | Build một màu đã sống được nếu chơi khéo |
| Chốt v0.2 (Túi khối): ×2,1 / ×1,5, Hồi I ×0,8 | 14% | 24% | 11% | 68% | 49% | Đạt mục tiêu, nhưng bỏ Túi theo phản hồi thiết kế |
| v0.3 Ấn Nguyên Tố, giữ ×2,1 / ×1,5 | 12% | 6% | 3% | 35% | 38% | Ngẫu nhiên hơn nên khó hơn |
| Chốt v0.3: ×1,85 / ×1,4, Hồi I ×0,8 | 20% | 12% | 10% | 50% | 58% | ✅ (v0.3) |
| v0.4 thêm Chiêu bàn cờ, bot chưa đọc chiêu | 11% | 4% | 4% | 33% | 30% | Khó hơn hẳn, đúng dự đoán |
| + bot đọc chiêu | — | — | — | 35% (không đọc: 20%) | — | Đọc chiêu là kỹ năng thật |
| Thử ×1,75 / ×1,3 | 18% | 6% | 6% | 44–51% | 41–43% | **Bóng Ma** chiếm khoảng 45% số lần thua (Ấn ×0,5 quá gắt) |
| Ấn Hồn đổi thành ×1,3 trúng / ×0,7 trượt, Phun lửa +1/ô, Rồng ⚔16, Bóng Ma ⚔12 | 22% | 17% | 9% | 68% | 70% | Số lần thua trải đều, nhưng hơi dễ |
| **Chốt v0.4: ×1,85 / ×1,4, Bóng Ma máu 124** | **15–18%** | 8–13% | 8% | **56–66%** | **61–67%** | ✅ (không đọc chiêu: 58%) |
| v0.4 đo lại cùng lúc với v0.5 (300 lượt) | 19% | 9% | 8% | 62% | 67% | Mốc so sánh |
| v0.6 thêm bản đồ, giữ ×1,85 / ×1,4 (200 lượt) | 59% | 18% | 12% | 79% | 85% | Quá dễ: thêm lửa trại, rương, cửa hàng, ít trận hơn |
| Thử ×2,4 / ×1,75 | 19% | 3% | 1% | 33% | 35% | Người chơi bừa đúng mức, nhưng người giỏi bị phạt quá nặng |
| **Chốt v0.6: ×2,25 / ×1,65, máu Trùm Hồi I ×0,85, bot giỏi giữ vàng cho cửa hàng (300 lượt)** | **28–31%** | 13% | 7% | **62%** | **66%** | ✅ Người giỏi thắng gấp khoảng 2 lần người chơi bừa. Bóng Ma vẫn chặn build một màu Lửa (chủ ý) |
| **v0.5 bộ chia khối mới, giữ ×1,85 / ×1,4 (300 lượt)** | **19%** | 14% | 9% | **69%** | **73%** | ✅ Có lợi một chút, chủ yếu cho người biết tính. Quá tải vẫn hiếm (≤ 0,02 lần mỗi lượt leo ở cả hai bản) |


**v0.7: đo độ khó theo người thật (×2,25 / ×1,65, 300 lượt mỗi ô; K là số nước khá nhất bot chọn ngẫu nhiên):**
| Bản | K | random | smart | Quá tải mỗi lượt leo |
|---|---|---|---|---|
| v0.6 (1 lượt xoay/tầng) | 1 (hoàn hảo) | 32% | 58% | 0 |
| v0.6 | 8 (người trung bình) | **6%** | **14%** | 0,39–0,73 |
| v0.6 | 16 (người mới) | 3% | 5% | 0,84–1,06 |
| Chỉ bộ chia khối mới, không xoay | 8 | 4% | 16% | 0,74–1,12 |
| Xoay tự do + bộ chia khối cũ | 8 | 29% | 55% | 0 |
| Xoay tự do + bộ chia khối cũ | 16 | 16% | 40% | 0,03–0,15 |
| **Chốt v0.7: xoay tự do + bộ chia khối mới** | 1 | 49–52% | 75–79% | 0 |
| **Chốt v0.7** | **8** | **30%** | **61%** | **0** |
| **Chốt v0.7** | 16 | 17% | 43% | 0,04–0,11 |
| Thử: khay nào cũng có khối cứu | 8 / 16 | 32% / 16% | 61% / 42% | như trên |

- Xoay tự do là thay đổi giúp nhiều nhất. Bộ chia khối mới thêm khoảng 5 điểm cho người chơi trung bình và giảm Quá tải ở người mới.
- Ép khay nào cũng có khối cứu không giúp thêm: điểm nghẽn là **nhìn ra chỗ đặt**. Vì vậy v0.7 thêm **gợi ý nước đi** (mục 4.5). Bot đã nhìn thấy mọi nước, nên mô phỏng không đo được tác dụng của gợi ý; cần người thật chơi thử.
- Giữ độ khó ×2,25 / ×1,65: người chơi trung bình thắng 30–61% tùy cách build, người chơi hoàn hảo 50–80%.

**v0.8: Cấp Phù Văn** (300 lượt; "mất" là % máu tối đa mất mỗi trận của bot K=8 random):

| Bản | K | random | smart | Quái thường mất máu Hồi I / II / III | Tinh anh chết (Hồi II) |
|---|---|---|---|---|---|
| v0.7 | 8 | 28% | 57% | 24% / 35% / 24% | 28% |
| v0.8 chốt | 1 | 74% | 94% | | |
| v0.8 chốt | 8 | 48–64% | 82–91% | 18% / 29% / 30% | 7% |
| v0.8 chốt | 16 | 48% | 82% | | |

- Đã thử 5 bộ số Hồi II–III; bộ chọn cho đường cong máu mất tăng đều thay vì dồn hết vào Hồi II. Hơi dễ hơn mục tiêu (bot K=8 ~50%) vì phản hồi của người chơi là quá khó.
- Bot luôn nghỉ khi máu < 35% nên không đo được ca "máu thấp vào tinh anh"; ca này được xử lý bằng thiết kế (không bị ép, cảnh báo, hồi sau trận).

\* Bot `smart` ở vòng đầu còn lỗi logic. Từ vòng thứ hai trở đi đã được sửa.

### 6.2 Kết luận (v0.3, cập nhật v0.4)
- **Kỹ năng được đền đáp:** người chơi giỏi thắng khoảng **50–58%**, người chơi bừa khoảng **20%**, tức gấp 2,5–3 lần. Khoảng cách nhỏ hơn bản Túi khối (khoảng 5 lần), đúng như dự kiến khi trả lại tính ngẫu nhiên. Mức này hợp với một game casual hơn.
- **Có 2 lối build ngang nhau khi chơi khéo:** một màu đạt 58%, hai màu đạt 50%.
- **Ấn chỉ có giá trị khi đi cùng cách đặt khối đúng:** khắc ấn theo hướng nhưng đặt khối kiểu ngây thơ (`duo`, `mono`) còn tệ hơn khắc bừa. Lý do là bỏ Lá và Vàng thì mất hồi máu và vàng. Build phải đi đôi với lối chơi, đây chính là chiều sâu mong muốn.
- **Đường cong độ khó:** Hồi I đã giảm 20% máu quái để người mới kịp trải nghiệm ấn và bảo vật trước Trùm 1.
- **v0.4: chiêu bàn cờ làm tăng giá trị của kỹ năng.** Khoảng cách giữa người giỏi và người chơi bừa tăng từ khoảng 2,7 lần lên khoảng 4 lần (15–18% so với 56–67%). Bóng Ma và Rồng Con vẫn là hai quái chặn build Lửa nhiều nhất. Đây là chủ ý (cả hai Kháng 🔥), nhưng cần theo dõi khi thử với người thật.
- **Việc tiếp theo:** cho 5–10 người thật chơi để tìm hệ số chuyển đổi giữa bot và người, rồi đưa bot vào CI.

---

## 7. Meta và giữ chân người chơi (bản thương mại)
| Hệ thống | Mô tả |
|---|---|
| **Pháp Sư** | 4 nhân vật, mỗi người có **tỷ lệ màu khởi đầu khác nhau**. Ví dụ: *Hỏa Sư* bắt đầu với 40% Lửa; *Thạch Sư* bắt đầu với Thợ Đá và ô Đá kéo được; *Thương Nhân* bắt đầu với 30 vàng và Đe Thợ Rèn |
| **Mở khóa bảo vật** | Ra mắt với 30 bảo vật, mở dần tới hơn 80 bằng thành tích (ví dụ "Bùng nổ 3 màu trong một lượt leo") |
| **Khối đặc biệt** (mở khóa) | Khối Cầu Vồng (tính là mọi màu khi cộng hưởng), Khối Bom (xóa vùng 3×3), Khối Rỗng (chiếm chỗ, gây ×2 khi vỡ). Xuất hiện ngẫu nhiên với tỷ lệ nhỏ, tăng được bằng Ấn đặc biệt |
| **Ascension 1–20** | Mỗi cấp thêm một luật khó: khay chỉ 2 khối, tắt gợi ý nước đi, quái có thêm đặc tính… |
| **Thử thách ngày** | Cùng một seed cho cả thế giới (cùng chuỗi khối, cùng quái, cùng lựa chọn ấn và bảo vật), bảng xếp hạng theo sát thương |
| **Cây Phù Văn** | Nâng cấp nhỏ, có giới hạn tối đa: +5 máu khởi đầu, +1 lần đổi miễn phí, +3 trọng số khởi đầu cho một màu tự chọn |

**Chỉ số mục tiêu:** giữ chân ngày 1 ≥ 45%, ngày 7 ≥ 18%, ngày 30 ≥ 7%. Thời gian chơi trung bình ≥ 25 phút mỗi ngày.

---

## 8. Kinh doanh
**Nguyên tắc: không bán sức mạnh trong lượt leo.**
| Nguồn thu | Chi tiết |
|---|---|
| Quảng cáo có thưởng | Hồi sinh 1 lần mỗi lượt leo · Đổi lựa chọn bảo vật hoặc khối miễn phí 1 lần mỗi tầng · Nhân đôi Mảnh Phù Văn |
| Quảng cáo xen kẽ | Tối đa 1 lần mỗi 2 lượt leo, không bao giờ chen giữa trận |
| Gói bỏ quảng cáo (4,99 USD) | Bỏ quảng cáo xen kẽ, quảng cáo có thưởng thành miễn phí |
| Battle Pass mùa (4,99 USD) | Skin khối, skin quái, hiệu ứng xóa và bùng nổ, khung avatar |
| Pháp Sư (2,99 USD hoặc mở bằng chơi) | Mỗi nhân vật có lối chơi khác, không mạnh hơn |

ARPDAU mục tiêu: 0,08–0,12 USD.

---

## 9. Mỹ thuật và âm thanh
- Phong cách 2D hoạt hình: khối bóng như kẹo hoặc đá quý trên nền tím đêm. Quái dạng blob "dễ thương mà ngầu". Đặc tính của quái hiện ra trên ngoại hình: có sừng là Ném đá hoặc Nện, có cánh là Hút máu, có mắt thứ ba là Ánh nhìn, có vành là Giáp, có vương miện là Trùm.
- Hiệu ứng Bùng nổ mỗi màu cần có VFX riêng: Lửa nổ tung, Băng đông thành tinh thể, Lá nở hoa, Vàng là mưa xu. Đây là khoảnh khắc "đáng quay clip" của game và là chất liệu chính cho quảng cáo UA.
### 9.1 Khối (v0.5)
- 6 khối được **dựng 3D trong Blender** (`art_src/blocks.blend`) và render nhìn thẳng thành ảnh 256×256 (`assets/blocks/*.png`): phiến bo góc có vát cạnh, bóng như kẹo, ký hiệu nổi ở giữa (giọt lửa, kim cương, lá có gân, ngôi sao). Đá là phiến xám nứt, không ký hiệu. Trứng nằm trong tổ rơm.
- Game thu nhỏ sẵn mỗi khối đúng cỡ điểm ảnh của ô bàn và ô khay một lần lúc mở (không phóng to thu nhỏ mỗi khung hình). Nếu thiếu file ảnh, game tự vẽ khối đá quý cùng kiểu bằng code.
- Mỗi Hồi có màu nền riêng (tím, tím đỏ, đỏ sẫm); gặp trùm thì quầng sáng sau quái chuyển đỏ.

### 9.2 Quái
- 12 quái có hình riêng vẽ bằng code (tai chuột, slime nhỏ giọt, nhện 4–6 mắt, golem khối có phù văn, dơi có cánh, ma có đuôi gợn, thằn lằn gai, hiệp sĩ mũ giáp, mắt vực một mắt lớn có xúc tu, rồng con có sừng và cánh, chúa tể sừng lớn). Mỗi tầng vẽ một lần vào ảnh, có bản nhắm mắt và bản trắng để chớp khi trúng đòn.
- Chuyển động: rơi xuống khi vào trận, thở nhẹ, gồng lên trước khi đánh, lao xuống khi đánh, méo và lóe trắng khi trúng, vỡ tung khi chết.

### 9.3 Hiệu ứng (VFX)
| Sự kiện | Hiệu ứng |
|---|---|
| Đặt khối | Khối nảy nhẹ, bụi nhỏ dưới chân |
| Xóa đường | Vỡ lần lượt từ chỗ vừa đặt, lóe trắng, mảnh vỡ của chính khối, vệt sáng quét đường, tia sáng bay tới đích |
| Trúng quái | Vòng sóng, tia lửa, số sát thương nảy lên, khựng hình (≥ 20), lóe màn (≥ 40), rung theo độ lớn |
| Quái đánh | Gồng, lao xuống, vết cào qua thanh máu, viền đỏ màn hình |
| Chiêu | Đá rơi từ trên xuống + bụi; Nện/Phun lửa: vệt đỏ và mảnh vỡ; Ánh nhìn: vệt tím, khối hóa đá nảy lên; trứng nở: vỏ vỡ |
| Hạ quái | Nổ sáng, vòng lớn, xu bay về góc vàng |
- Hạt dùng lại từ một bể chung, giới hạn 260 / 150 / 70 hạt theo 3 mức chất lượng. Ánh sáng là ảnh vẽ sẵn, không dùng đổ bóng mờ của canvas.

### 9.4 Âm thanh: bảng tín hiệu
Hiệu ứng âm thanh tổng hợp ngay trong game (để đổi theo combo, độ lớn đòn). Mỗi âm phát lại lệch cao độ ngẫu nhiên khoảng ±3–6% nên không bị lặp đơ. Nhạc tự nhỏ đi (khoảng 5–7 dB) khi quái đánh, khi Quá tải, khi đòn ≥ 40.
| Nhóm | Âm | Báo hiệu gì |
|---|---|---|
| Báo trước (quái) | Tích tắc, cao dần khi còn ít chấm | Quái vừa đếm lùi 1 |
| | Đá lạo xạo / tiếng "bóp" ướt / tiếng đe / quãng ba cung đi lên / tiếng xì lửa / tiếng gầm trầm | Còn 1 chấm, kèm loại chiêu: Ném đá / Đẻ trứng / Nện / Ánh nhìn / Phun lửa / đánh thường |
| | Tiếng gió hút lên | Quái gồng (ngay trước khi đánh) |
| Thao tác (< 0,4 s) | Cạch nhẹ, tiếng nhấc, tiếng đặt trầm, tiếng xoay, tiếng cất vào ô Giữ, tiếng trả về khay | Nhấc / đặt / xoay / giữ / thả hỏng |
| Kết quả | Chuỗi nốt gảy đi lên theo đúng giọng nhạc, bắt đầu cao hơn mỗi bậc combo; thêm tiếng trầm khi ≥ 2 đường | Xóa đường |
| | Tiếng đấm trầm, nặng hơn theo sát thương | Trúng quái |
| | Chuông thủy tinh / nốt hồi máu / tiếng xu | Nhận Khiên / máu / vàng |
| | Mỗi màu một tiếng Bùng nổ riêng | Bùng nổ nguyên tố |
| Trạng thái | Nhịp tim khi máu < 30% | Sắp chết |
| | Hai nốt đi xuống | Mất Combo |
| | Hai nốt vui | Né được chiêu |
| Nhạc | Vòng nhạc trận thường và trận trùm (file từ REAPER nếu có, không có thì nhạc tổng hợp sẵn trong game) | Nhạc nhỏ và mờ đi khi mở bảng chọn |
- Nút loa trên màn chơi đổi 3 chế độ: bật hết / tắt nhạc / tắt hết.
- **Nhạc v0.5 (REAPER, `audio_src/`):** trận thường Rê Dorian 100 BPM, 32 ô nhịp (76,8 s), −16,9 LUFS; trận trùm Rê thứ 128 BPM, 32 ô nhịp (60 s), −16,3 LUFS. Mỗi file có thêm 2 s đuôi; game phát bản kế tiếp đúng một vòng sau, đè lên đuôi, nên không có chỗ nối. Các tiếng xóa hàng và nhạc hiệu được lên giọng theo nốt Rê để hợp với nhạc.

---

## 10. Kỹ thuật
- **Prototype:** một file HTML5 Canvas, không dùng thư viện ngoài. Hàm `computeOutcome` là **hàm thuần**, dùng chung cho kết quả thật, cho xem trước khi kéo và cho bot. Nhờ vậy những gì người chơi thấy luôn khớp với những gì xảy ra.
- **Bot cân bằng:** `node tools/sim.js [số lượt] [all|random|smart|…] [hệ số máu] [hệ số sát thương]`. Từ v0.5 game có chế độ "không hình, không tiếng" cho bot: luật chỉ báo sự kiện qua `FX.*`, phần hình và tiếng không bao giờ đổi trạng thái game. Kết quả có thêm `gameOverloads` (số lần Quá tải mỗi lượt leo). Từ v0.6 bot tự đi bản đồ: bot `smart` chọn ô theo máu, vàng và build (ví dụ máu < 60% thì ưu tiên lửa trại), các bot khác chọn ngẫu nhiên; `kinds` đếm số lần ghé mỗi loại ô.
- **Đóng gói tài nguyên:** `node tools/pack.js` gói ảnh khối và nhạc vào `assets/pack.js` để mở thẳng `index.html` từ ổ đĩa vẫn chạy. Thử trên máy: `node tools/serve.js` rồi mở `http://localhost:8137`.
- **Hiệu năng (v0.5), khung 690×1249, thời gian JS cho 1 lần vẽ:**

| Tình huống | v0.4 | v0.5 |
|---|---|---|
| Đứng yên | 0,30 ms | 0,32 ms |
| Đang kéo khối (có xem trước) | 0,28 ms | 0,30 ms |
| Nhiều hiệu ứng (180 hạt, 24 ô vỡ, 6 số, 1 băng rôn) | 0,44 ms | 0,82 ms (hiệu ứng nhiều và đẹp hơn hẳn) |
| Số lần vẽ mỗi giây khi đứng yên / khi mở bảng | 60 / 60 | 30 / 4 |
- Cách giữ nhẹ: nền tĩnh vẽ một lần; khối, quái, ánh sáng là ảnh vẽ sẵn; các phép tính cho giao diện (khối nào đặt được, nhãn quái, nhóm cộng hưởng, xem trước sát thương) chỉ tính lại khi trạng thái đổi; không đổ bóng mờ; hạt dùng lại; tự hạ chất lượng nếu khung hình chậm (đổi tay trong bảng **?**).
- **Không nên đổi:** `computeOutcome` dùng chung cho thật, xem trước và bot (đảm bảo khớp nhau); giữ một thẻ `<script>` chính để `sim.js` đọc được; cách tính sát thương và chỉ số quái đã cân bằng.
- Chưa đo trên điện thoại thật (khung trình duyệt nhúng khi thử bị hạ nhịp vẽ nên không đo được FPS thật).
- **Bản thương mại:** Unity 6. Logic chạy theo seed tất định để làm Thử thách ngày và để server phát lại input chống gian lận. Dữ liệu quái và bảo vật lưu dạng ScriptableObject. Bot chạy trong CI.

---

## 11. Lộ trình
| Giai đoạn | Thời gian | Kết quả |
|---|---|---|
| ✅ Prototype v0.1 | Xong | Lối chơi cốt lõi |
| ✅ Prototype v0.2 | Xong | Cộng hưởng, Bùng nổ, Giữ/Xoay, Điểm yếu/Kháng/Giáp, 20 bảo vật, bot 6 kiểu người chơi |
| ✅ Prototype v0.3 | Xong | Bỏ Túi khối, thay bằng Ấn Nguyên Tố (giữ tính ngẫu nhiên). Cân bằng lại |
| ✅ Prototype v0.4 | Xong | Chiêu bàn cờ báo trước (Ném đá, Đẻ trứng, Nện, Ánh nhìn, Phun lửa, Ấn Hồn). Bot đọc chiêu. Cân bằng lại |
| ✅ Prototype v0.8 | Xong | Cấp Phù Văn, hồi máu sau trận, tinh anh không bị ép + cảnh báo, cân bằng lại theo Hồi; khối đá phù văn, hiệu ứng và tiếng ăn hàng mới (v0.7b) |
| ✅ Prototype v0.7 | Xong | Xoay tự do, bộ chia khối tính hướng xoay và cứu bàn, gợi ý nước đi, bot mô phỏng người thật (K) |
| ✅ Prototype v0.6 | Xong | Bản đồ có nhánh mỗi Hồi, 7 loại ô, 7 cổng đổi luật, 5 sự kiện, cửa hàng. Bot biết chọn đường. Cân bằng lại |
| ✅ Prototype v0.5 | Xong | Dạy luật lại từ đầu (Cách chơi có hình, nước đi hướng dẫn, bong bóng gợi ý), bộ chia khối có lợi một chút, khối render Blender, 12 quái có hình riêng, hệ VFX và âm thanh mới, vẽ tiết kiệm pin |
| Thử nghiệm với người chơi | 2 tuần | 10 người thử: đo tỷ lệ thắng thật, xem người chơi có hiểu Cộng hưởng và Ấn Nguyên Tố không, đo thời gian mỗi tầng |
| Vertical slice (Unity) | 6 tuần | Hồi I hoàn chỉnh mỹ thuật và âm thanh, 2 Pháp Sư, 30 bảo vật, 3 khối đặc biệt |
| Soft launch | 3 tháng | Đo CPI, giữ chân ngày 1/7/30, ARPDAU. A/B độ khó Trùm 1 |
| Ra mắt toàn cầu | Tháng 7–8 | 4 Pháp Sư, hơn 50 bảo vật, Thử thách ngày, Battle Pass |

## 12. Rủi ro
| Rủi ro | Cách giảm thiểu |
|---|---|
| Quá nhiều hệ thống so với người chơi Block Blast | Dạy từng khái niệm theo tầng (mục 5). Có chế độ "Thư giãn" không có quái. Xem trước sát thương giúp người chơi học bằng cách nhìn, không cần đọc |
| Cộng hưởng khó hiểu | Ô sẽ vỡ phát sáng ngay khi đang kéo khối. Có banner "CỘNG HƯỞNG" mỗi lần xảy ra |
| Màn Khắc ấn làm chậm nhịp chơi | Màn hình 1 chạm, có nút "Bỏ qua", thẻ chọn hiện ngay tỷ lệ trước và sau |
| Người chơi muốn kiểm soát nhiều hơn (như bản Túi khối) | Có thể đưa Túi khối trở lại thành một **Pháp Sư riêng** ("Thợ Rèn") cho người chơi thích deckbuilding, không áp dụng cho chế độ chính |
| Một build áp đảo các build khác | Bot đo tỷ lệ thắng theo từng build sau mỗi lần chỉnh dữ liệu. Quái có Kháng và Giáp để khắc chế từng hướng |

---

### Nguồn tham khảo thị trường
- [PocketGamer.biz – The most downloaded mobile games of 2025](https://www.pocketgamer.biz/the-most-downloaded-mobile-games-of-2025)
- [Game World Observer – Mobile market 2025 (Sensor Tower)](https://gameworldobserver.com/2026/01/21/in-2025-the-revenue-of-the-mobile-gaming-market-grew-but-only-slightly-analysis)
- [PocketGamer.biz – Puzzle accounts for 44% of casual mobile earnings in H1 2026](https://www.pocketgamer.biz/puzzle-accounts-for-44-of-casual-mobile-earnings-in-h1-2026/)
- [AppMagic – Casual Games Report H1 2026](https://appmagic.rocks/research/casual-report-H12026?hl=en)
- [AppMagic – Top 10 Hybridcasual Puzzles Q3 2026](https://appmagic.rocks/research/Hybridcasual-Puzzles-Q32026)
- [GameRefinery – Mobile game market review April 2026](https://www.gamerefinery.com/mobile-game-market-review-april-2026/)
