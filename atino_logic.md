# Logic KOC trên app.atino.vn/kol

Đọc ở chế độ chỉ xem vào ngày 04/12/2026 và 09/12/2026. Số liệu ví dụ lấy tại thời điểm đọc.
Trong file, "nguyên văn" nghĩa là chép từ tooltip trên web. "Suy ra" nghĩa là tự tính lại từ số liệu, web không ghi.

---

## 0. Định nghĩa chung (dùng ở mọi trang)

| Chỉ số | Công thức |
|---|---|
| View | View TikTok + View Facebook |
| Share | Share TT + Share FB |
| Chi phí | Tổng giá booking. Giá trống tính 0. Tuỳ trang mà tính cả booking chưa có link hay không (xem từng trang) |
| CPM | Chi phí ÷ View × 1.000. **Chỉ tính booking có view** |
| Chi phí/Share | Chi phí ÷ Share. **Chỉ tính booking có view**. Đây là "Chỉ số chính để đánh giá KOC" |
| View/Share | View ÷ Share. Càng thấp càng tốt. Nếu **> 3 lần trung vị** của các booking thì nghi buff view |
| ER | (Like + Share + Bình luận) ÷ View |
| CPE | Chi phí ÷ (Like + Share + BL), chỉ tính booking có view |
| View/booking | View ÷ số booking có view |
| Đăng đúng lịch | Video đăng trong thời gian đợt hoặc sớm tối đa 3 ngày, chia cho số video có ngày đăng |

Booking có view = 0 không được tính vào CPM, Chi phí/Share và CPE.

---

## 1. Hạng A/B/C/D

So **Chi phí/Share của KOC** với **trung vị Chi phí/Share của các booking**:

- A: ≤ 60% trung vị
- B: ≤ 100%
- C: ≤ 200%
- D: cao hơn 200%, hoặc không có share

Lưu ý: ở trang Tổng quan, Hạng dùng phạm vi **theo bộ lọc đang chọn**. Còn Đánh giá book tiếp (mục 2) luôn dùng **toàn bộ lịch sử**.

---

## 2. Đánh giá book tiếp (tooltip, nguyên văn)

> Tính trên toàn bộ lịch sử (không theo bộ lọc), cùng cách với trang Quản lý KOC: Hạng A/B → Nên book tiếp · C → Cân nhắc · D → Hạn chế. Xét 2 đợt gần nhất có view: nghi buff view (View/Share > 3 lần trung vị) → ít nhất Cân nhắc; CPM hoặc Chi phí/Share > 2 lần trung vị, hoặc không có share → ít nhất Hạn chế. View giảm 3 đợt liên tiếp → hạ thêm 1 mức (tới Dừng) · Chưa có view hoặc chưa có hồ sơ KOC → Chưa có dữ liệu

Các bước tính:

1. **Mức gốc** lấy từ Hạng tính trên toàn lịch sử: A/B → Nên book tiếp, C → Cân nhắc, D → Hạn chế.
2. Xét **2 đợt gần nhất có view**. "Ít nhất X" nghĩa là nếu đang tốt hơn X thì bị hạ xuống X.
   - Nghi buff view → ít nhất Cân nhắc.
   - CPM > 2× trung vị, hoặc Chi phí/Share > 2× trung vị, hoặc không có share → ít nhất Hạn chế.
3. View giảm 3 đợt liên tiếp → hạ thêm 1 mức. Mức thấp nhất là Dừng.
4. Kênh TikTok không còn hoạt động → **Dừng**. Không hoạt động nghĩa là kiểm tra lỗi 2 lần liên tiếp, hoặc hơn 60 ngày không đăng video.
5. Chưa có view, hoặc chưa có hồ sơ KOC → Chưa có dữ liệu.

**Lý do** hiển thị theo dạng: "Chi phí/share X₫, rẻ|tốt|đắt|rất đắt · CPM gần đây Y₫, rẻ|tốt|đắt hơn mức chung|đắt gấp N lần · Nghi buff view … · View giảm 3 đợt liên tiếp". Chi phí/share trong lý do là số của 2 đợt gần nhất.

- Ví dụ: manxuatgia có Hạng A theo toàn lịch sử, nhưng bị **Dừng**. Lý do: 2 đợt gần nhất có chi phí/share 909.091₫, CPM gấp 23,1 lần mức chung, và view giảm 3 đợt liên tiếp.
- Phân bố ngày 09/12 (958 KOC):

  | Đánh giá | Số KOC |
  |---|---|
  | Nên book tiếp | 255 |
  | Cân nhắc | 86 |
  | Hạn chế | 491 |
  | Dừng | 73 |
  | Chưa có dữ liệu | 53 |

---

## 3. ĐIỂM DỰ BÁO (trang Kế hoạch ngân sách, tooltip cột "điểm", nguyên văn)

> Điểm 0–100, so với mọi KOC (toàn bộ lịch sử, không theo bộ lọc):
> 40% Chi phí/share kỳ vọng + 20% Share kỳ vọng + 15% View/share + 10% CPM kỳ vọng + 7,5% độ ổn định view + 7,5% xu hướng view
> Mỗi chỉ số quy ra thứ hạng phần trăm (chi phí, View/share: thấp là tốt). Kỳ vọng = trung bình trọng số 0,7 giảm dần từ đợt mới về cũ, giá theo lần book gần nhất
> Ít đợt thì kéo về 50: 1 đợt × 0,7 · 2–3 đợt × 0,85

Diễn giải:

- **Percentile rank**: mỗi chỉ số được đổi thành thứ hạng phần trăm (0–100) so với tất cả KOC.
  - Với Chi phí/share, CPM và View/share: giá trị **thấp** được điểm cao.
  - Với Share, độ ổn định và xu hướng: giá trị **cao** được điểm cao.
- **"Kỳ vọng"** là trung bình có trọng số qua các đợt. Đợt mới nhất có trọng số 1, đợt trước 0,7, rồi 0,49, và cứ thế giảm. Giá dùng giá của **lần book gần nhất**.
  - Ví dụ: Chi phí/share kỳ vọng = giá gần nhất ÷ share kỳ vọng.
- **Kéo về 50** khi KOC có ít đợt: điểm = 50 + (điểm thô − 50) × hệ số.
  - Hệ số = 0,7 nếu có 1 đợt, 0,85 nếu có 2–3 đợt.
  - Suy ra: từ 4 đợt trở lên thì giữ nguyên điểm.
### Công thức chính xác (đọc từ mã JS của web, hàm `Fs`, ngày 09/12/2026)

Với mỗi KOC (gộp mọi booking của KOC đó, **không tách theo tỉnh**):

1. Xếp các booking từ đợt mới đến đợt cũ, theo ngày bắt đầu đợt. Chọn `u` = các booking có view. Nếu KOC không có booking nào có view thì dùng tất cả booking.
2. Trọng số của booking thứ i (i = 0 là mới nhất) là `w_i = 0,7^i`.
3. Tính các chỉ số:
   - `expView` = Σ view·w ÷ Σ w. View = TT + FB.
   - `expShare` = Σ (shareTT + shareFB)·w ÷ Σ w.
   - `price` = giá của booking **mới nhất có giá**. Nếu không có thì lấy giá trong hồ sơ KOC.
   - `expCPM` = price ÷ expView × 1000.
   - `expCPS` = price ÷ expShare.
   - `vps` = Σ view ÷ Σ share, tính trên `u` và không có trọng số.
   - `cons` (độ ổn định) = max(0, 1 − min(1, CV)). CV = độ lệch chuẩn tổng thể của view ÷ trung bình view. **Cần ít nhất 2 đợt**, nếu không thì cons = 0,5.
   - `trend` (xu hướng) = (trung bình view của 2 đợt mới nhất) ÷ (trung bình view của mọi đợt). **Cần ít nhất 3 đợt**. Điểm xu hướng r = clamp(trend − 0,5; 0; 1). Nếu không đủ 3 đợt thì r = 0,5.
4. Tính **percentile** cho 4 chỉ số expCPS, expShare, vps, expCPM:
   - Lấy tất cả KOC có giá trị hữu hạn, sắp xếp tăng dần.
   - Thứ hạng = (số KOC có giá trị nhỏ hơn) ÷ (n − 1).
   - expCPS, vps và expCPM được đảo lại (1 − thứ hạng), vì thấp là tốt.
   - ⚠ Nếu KOC không có giá trị cho chỉ số đó, percentile = **0**.
5. Điểm thô = 100 × (0,4·P(expCPS) + 0,2·P(expShare) + 0,15·P(vps) + 0,1·P(expCPM) + 0,075·cons + 0,075·r).
6. Điểm cuối = round(50 + (Điểm thô − 50) × hệ số).
   - Hệ số = 1 nếu có ít nhất 4 đợt có view, 0,85 nếu có 2–3 đợt, 0,7 nếu có 1 đợt.
   - Nếu KOC không có view nào thì điểm = 50.

Các cột khác trong danh sách KOC gợi ý:

- **View dự kiến** (nguyên văn): "trung bình view các đợt đã có view, trọng số 0,7 giảm dần từ đợt mới về cũ".
- **CPM dự kiến** = giá gần nhất ÷ view dự kiến × 1.000. Công thức này là **suy ra**: hoanggioilangthang có giá 1.000.000 và view dự kiến 48,6K, ra ≈ 20.576, khớp con số 20.593 trên web.
- Ví dụ Hà Nội, các KOC đứng đầu:

  | KOC | Giá gần nhất | View dự kiến | Điểm |
  |---|---|---|---|
  | hoanggioilangthang | 1tr | 48,6K | 92 |
  | huyenmikodidau | 1tr | 23,8K | 91 |
  | chillwith_dnt | 2tr | 40,7K | 90 |

---

## 4. Kế hoạch ngân sách KOC (/kol/bao-cao/ke-hoach-ngan-sach)

- **Ngân sách** = DT dự kiến (Target) × 5,5% (Mục tiêu CP/DT, có thể chỉnh trên trang).
- **Ngân sách ads FB** = DT dự kiến × 1,5%. **Chi phí ads FB thực tế** lấy từ BigQuery.
- **Kế hoạch đã lên** = tổng giá các booking đã thêm vào các đợt bắt đầu trong tháng, tính theo tỉnh của booking. Số nhỏ bên dưới là số KOC và % = Kế hoạch ÷ DT dự kiến.
- **Còn dư / vượt** = Ngân sách − Kế hoạch.
- Các cột khác:
  - Chi phí TB/tháng.
  - So với TB (×).
  - CP/DT lịch sử.
  - CPM lịch sử: nếu tỉnh thiếu dữ liệu thì dùng CPM chung.
  - Giá TB/booking.
  - Số booking gợi ý = Ngân sách ÷ Giá TB.
  - View dự kiến (tỉnh) = Ngân sách ÷ CPM lịch sử × 1.000.
- **KOC gợi ý** (nguyên văn): "KOC đã từng book ở tỉnh, đánh giá "Nên book tiếp" hoặc "Cân nhắc" và có giá. Xếp theo đánh giá rồi Điểm dự báo, lần lượt chọn KOC còn vừa ngân sách (giá = lần book gần nhất)". Số nhỏ là tổng số KOC đủ chuẩn.
- **Còn trống** = Ngân sách − Chi phí KOC gợi ý.
- Ví dụ T12/2026: đã gợi ý 341 KOC, tổng 768,7tr.
  - Hà Nội: DT dự kiến 20,17 tỷ, Ngân sách 1,109 tỷ, KH đã lên 173,6tr (59 KOC). CPM lịch sử 45.071, Giá TB 3,4tr, 324 booking gợi ý. Có 59/59 KOC đủ chuẩn, tổng 209,3tr, còn trống 899,9tr.
- ⇒ **KOC chưa từng book ở tỉnh thì KHÔNG BAO GIỜ được gợi ý.** Ngân sách còn trống là phần dành cho KOC mới hoặc KOC chưa có lịch sử ở tỉnh đó.

---

## 5. Các trang báo cáo khác

### Tổng quan (/kol/bao-cao/tong-quan)

- Lọc theo tỉnh, đợt, nhân sự (người thêm KOC) và tháng.
- Chi phí tính cả booking chưa có view. CPM chỉ tính booking có view.
- "Top 10% KOC chiếm X% view" (ngày 09/12 là 65,9%).
- Mục **Cần chú ý** gồm:
  - Link sai.
  - Chưa cào được view.
  - Chưa dán link.
  - Có link nhưng 0 view.
  - KOC có CPM > 3× trung vị. Trung vị CPM theo KOC là 112.220.
  - KOC hạng A ≥3 đợt, nên giữ quan hệ.
  - KOC chưa ghi người thêm.
- Có Báo cáo theo tháng (theo tháng bắt đầu đợt) và bảng Thời điểm đăng.

### Hiệu quả từng đợt (/kol/bao-cao/hieu-qua-dot)

**So sánh theo tháng**

- Chi phí của mỗi đợt được tính vào **tháng bắt đầu** đợt.
- CP/DT có mục tiêu ≤ 5,5%. Màu: ≤5,5% xanh, ≤6,9% vàng, cao hơn là đỏ.
- Từ tháng hiện tại trở đi, doanh thu = target.
- Cột ± = (tháng này − tháng trước) ÷ tháng trước.
- Bấm vào một tỉnh để xem từng KOC qua các tháng, kèm đánh giá.

**KOC qua các đợt**

- Ma trận KOC × đợt. Màu ô theo hạng Chi phí/share của từng đợt.
- Xu hướng = (View đợt gần nhất − View đợt đầu) ÷ View đợt đầu. Chỉ tính các đợt có view, cần ít nhất 2 đợt.

**Từng đợt**

- Chi phí dự kiến = tổng giá mọi booking.
- Chi phí thực tế = chỉ các booking đã dán link.
- Có cột CPE.

**Video book vs thường** — QUAN TRỌNG cho KOC mới

- So video Atino book với tối đa 10 video thường gần nhất của KOC. Bỏ qua video ghim, video có nhắc Atino, video trùng link booking và video đã ẩn.
- Ngày 09/12, xét 348 KOC:

  | Chỉ số | Giá trị |
  |---|---|
  | Trung vị view của video book so với video thường | **55,8%** |
  | Trung vị Share/1.000 view của video book so với video thường | **69%** |
  | KOC có view video book ≥ view video thường | chỉ 27,9% |

- ⇒ Muốn ước tính KOC mới từ video thường thì nhân view với khoảng 0,56 và share/view với khoảng 0,69. Gộp lại, share ≈ 0,39 lần mức của video thường.

### Đánh giá theo tỉnh thành (/kol/bao-cao/tinh-thanh)

- Cột:
  - KOC trong kho, KOC đã book.
  - Giá TB = chi phí ÷ số booking.
  - CPM, Chi phí/Share.
  - "CPM so với chung" = CPM tỉnh ÷ CPM chung. Dưới 100% là rẻ hơn; trên 150% tô đỏ.
  - KOC nổi bật.
- Số liệu ngày 09/12:
  - CPM chung 54.260.
  - HCM: CPM 29.866 (55%).
  - Hà Nội: CPM 45.071.
  - Đắt nhất: Quảng Ninh 422%, Lào Cai 368%, Hải Phòng 271%.

### Tổng hợp theo tỉnh (/kol/bao-cao/tong-hop-tinh)

- Lọc theo khoảng ngày. KOC được tính theo ngày bắt đầu chiến dịch, gồm mọi booking.
- Doanh thu thực tế lấy từ cashflow cửa hàng.
- Ads FB = Spend × 1,1132 (đã gồm phụ phí). View của Ads = impressions.
- **Tổng chi phí = KOC + Ads FB.** Chi phí/DTTT tô đỏ khi > 100%.
- Cột "SL KOC" thực ra là **số booking**.
- Ngày 01–08/12/2026: 35 tỉnh, DT 10 tỷ, chi phí/DT 8,3%.
- ⚠ Trang này **có cộng Ads FB**. Trang So sánh theo tháng và Kế hoạch ngân sách (5,5%) chỉ tính **chi phí booking**; ads có ngân sách riêng 1,5%.

### Chi phí theo tỉnh (/kol/bao-cao/chi-phi)

- Bảng tỉnh × chiến dịch, mỗi ô gồm: Chi phí (giá trống = 0, tính cả booking chưa có link), SL TT, View TT, SL FB, View FB.

### Đăng muộn (/kol/bao-cao/dang-muon)

- Lệch = Ngày đăng TT − Ngày air.
  - Lệch > 0 → Muộn.
  - Lệch ≤ 0 → Đúng/Sớm.
  - Có ngày air nhưng chưa có ngày đăng → Chưa đăng.
  - Không có ngày air → Chưa đặt lịch.
- Ngày 09/12: 707 muộn, 1.351 đúng/sớm, 16 chưa đăng, 4.264 chưa đặt lịch air (67%).
- **Không** ảnh hưởng Hạng hay Đánh giá.

### KOC theo ngày, Hiệu suất KOC, Hiệu suất video, Tất cả video

- Chỉ là nhật ký và số liệu thô, **không có công thức đánh giá**.
- Hiệu suất video chỉ tính video TikTok đã có view. Tương tác = Like + BL + Share.

### Chi tiết chiến dịch (/kol/chien-dich/{id})

- Có cài đặt "Chốt view sau N ngày kể từ ngày đăng". Ngày chốt view = Ngày đăng + N.
- Chi phí = giá các booking **đã có link**. Chi phí dự kiến = giá **mọi** booking.
- CPV = giá các booking có link và có view ÷ view.
- Cảnh báo:
  - Chưa có link.
  - **Giá lệch > 30%** so với giá cũ (có cột Giá cũ / Chênh lệch).
- View, like, share, cmt và ngày đăng do crawler ghi. Tài khoản thường chỉ điền được Giá khi ô còn trống.
- Ví dụ đợt "Tháng 12 - Xmas đợt 1" (01–25/12): 329 booking, chi phí dự kiến 720,3tr, 127 booking có giá lệch > 30%.

### Danh sách KOC (/kol/danh-sach-koc)

- Hiển thị Hạng, Mức gốc, Đánh giá và trạng thái Kênh theo đúng mục 1 và mục 2.
- File xuất ra có các cột hồ sơ, kể cả "4fb".

---

## 5b. Chi tiết đọc từ mã JS (`/assets/index-Ml1eq9cK.js`, ngày 09/12/2026)

### Dựng dữ liệu (hàm `Mc`)

- **View** = tv + fv. **Tương tác** = like + share + BL, cộng cả TT và FB.
- **Thời điểm đăng:** so ngày đăng với ngày bắt đầu và ngày kết thúc **đợt**.
  - Không có ngày đăng mà có view → "Không rõ ngày đăng". Không có ngày đăng, không có view → "Chưa đăng".
  - Đăng trước ngày bắt đầu đợt tối đa 3 ngày → Sớm ≤3. Sớm hơn nữa → Sớm >3.
  - Đăng sau ngày kết thúc đợt → Sau khi kết thúc. Còn lại → Trong đợt.
- **Đánh giá (verdict) do server trả về** qua mảng `[tên, mức, lý do]`. KOC không có verdict → "Chưa có dữ liệu".
  - Mã JS **không** tính lại đánh giá. Quy tắc đầy đủ chỉ có trong tooltip `koc.verdict`, đã chép ở mục 2.
  - Bổ sung từ tooltip: khi kênh ngừng hoạt động → Dừng, nhưng **Hạng giữ nguyên**.

### Tổng hợp (hàm `Ne`)

Các chỉ số dưới đây dùng `pd` = tổng giá của các booking **có view**.

| Chỉ số | Công thức |
|---|---|
| cpv | pd ÷ view |
| CPM | cpv × 1000 |
| cps | pd ÷ share |
| cpe | pd ÷ tương tác |
| vps | view ÷ share |
| er | tương tác ÷ view |
| avgPrice | tổng giá (**gồm cả booking chưa có view và giá 0**) ÷ số booking |
| viewPer | view ÷ số booking có view |
| onTime | (Trong đợt + Sớm ≤3) ÷ số booking có ngày đăng |

### Hạng (hàm `wt`)

- **Trung vị** là trung vị của **từng booking**: giá ÷ (shareTT + shareFB). Chỉ tính các booking có share > 0 **và** giá > 0, lấy trong tập booking đang xét (theo bộ lọc).
- KOC: nếu share = 0 thì D. Nếu không thì so cps với trung vị: ≤ 0,6 trung vị → A, ≤ trung vị → B, ≤ 2 trung vị → C, còn lại → D.

### Màu CP/DT

- ≤ 5,5% → xanh.
- ≤ 6,875% (= 5,5% × 1,25) → vàng.
- Cao hơn → đỏ.

### Giá mới nhất

Có **2 cách khác nhau** trên web:

- **Trang Danh sách KOC** (tooltip `koc.newPrice`): giá của booking mới nhất có giá > 0. "Mới nhất" xét lần lượt theo Ngày đăng, rồi Ngày air, Ngày quay, Ngày bắt đầu chiến dịch, Ngày tạo.
- **Điểm dự báo và Kế hoạch ngân sách** (hàm `Fs`): giá của booking có giá, thuộc đợt có **ngày bắt đầu mới nhất**. Nếu không có thì lấy giá trong hồ sơ KOC.

### Kế hoạch ngân sách (hàm `ml`), chính xác

Ký hiệu:

- `M` = các tháng **thực tế** có trong `rev` (12 tháng doanh thu, không gồm tháng dự kiến).
- `j` = các booking thuộc đợt có **ngày bắt đầu nằm trong M**.

Với mỗi tỉnh có doanh thu dự kiến trong tháng đang chọn:

| Cột | Công thức |
|---|---|
| Ngân sách | DT dự kiến × Mục tiêu CP/DT (mặc định 5,5%, chỉnh được) |
| Ngân sách ads FB | DT dự kiến × 1,5% |
| Chi phí TB/tháng | tổng giá booking của tỉnh trong `j` ÷ **số tháng trong M**. Tháng không có booking vẫn được tính vào mẫu số |
| So với TB | Ngân sách ÷ Chi phí TB/tháng |
| CP/DT lịch sử | tổng giá booking của tỉnh trong `j` ÷ tổng doanh thu của tỉnh trong M |
| CPM lịch sử | cpv của tỉnh × 1000 nếu tỉnh có view. Nếu không thì dùng **CPM chung của toàn bộ `j`** và ghi chú "CPM chung" |
| Giá TB/booking | avgPrice của tỉnh. Nếu tỉnh không có booking thì dùng avgPrice chung |
| Số booking gợi ý | Ngân sách ÷ Giá TB |
| View dự kiến | Ngân sách ÷ cpv |
| Kế hoạch đã lên | tổng giá booking thuộc đợt bắt đầu trong tháng đang chọn, theo tỉnh của booking |

**Chọn KOC gợi ý:**

1. **Ứng viên:** các KOC có booking ở tỉnh đó **trong `j`**, tức đợt bắt đầu trong 12 tháng có dữ liệu doanh thu. KOC chỉ book trước khoảng đó thì không được tính.
2. **Lọc:**
   - Đánh giá là Nên book tiếp (mức 0) hoặc Cân nhắc (mức 1). KOC chưa có đánh giá được tính là mức 2, nên bị loại.
   - Giá > 0.
3. **Sắp xếp** theo mức đánh giá, rồi theo Điểm dự báo giảm dần.
4. **Chọn tham lam:** duyệt lần lượt từng KOC. KOC nào còn vừa phần ngân sách còn lại thì lấy, không vừa thì **bỏ qua và xét tiếp** KOC sau.
5. **Còn trống** = Ngân sách − tổng giá các KOC đã chọn.

⚠ Một KOC từng book ở nhiều tỉnh có thể được gợi ý ở **nhiều tỉnh cùng lúc**. Khi cộng tổng toàn chuỗi, KOC đó có thể bị tính trùng.

### Tooltip Danh sách KOC (nguyên văn rút gọn)

- **Hạng:** so Chi phí/Share của KOC với trung vị Chi phí/Share của mọi booking. A ≤ 60%, B ≤ 100%, C ≤ 200%, D cao hơn hoặc không có share.
  - "Chưa có" = chưa booking nào có view.
  - "buff?" = View/Share > 3 lần trung vị.
- **Hoạt động kênh:** xét theo lần lấy video kênh TikTok gần nhất.
  - Ngừng hoạt động = không truy cập được kênh (khoá, riêng tư, đổi tên) ở 2 lần kiểm tra liên tiếp, hoặc đã quá 60 ngày không đăng video mới.
  - Chưa kiểm tra = chưa lấy được video kênh lần nào.
- **View/Follow** = (View ÷ Số booking) ÷ Follow.
- **Tương tác ở Danh sách KOC** chỉ tính TikTok, không gồm FB.

### Test "View giảm 3 đợt liên tiếp" (09/12/2026)

**Cách test:** tự tính rồi so với lý do server ghi trong `verdicts`. Trong 953 KOC, server ghi "View giảm 3 đợt" cho 113 KOC.

| Cách hiểu | Đúng | Thừa | Thiếu |
|---|---|---|---|
| **3 đợt gần nhất CÓ VIEW giảm dần (2 lần giảm), xếp theo ngày bắt đầu đợt, gộp view theo đợt** | **102** | 9 | 11 |
| Như trên nhưng xếp theo id đợt | 106 | 11 | 7 |
| Như trên nhưng xếp theo ngày đăng, hoặc chuỗi ngày đăng → air → quay → bắt đầu | 103–105 | 13–14 | 8–10 |
| 4 đợt có view (3 lần giảm) | 30 | 1 | 83 |
| 3 đợt được book gần nhất, **tính cả đợt 0 view** | 101 | **124** | 12 |
| 4 đợt được book, tính cả 0 view | 63 | 2 | 50 |
| Bất kỳ 3 đợt liên tiếp nào trong lịch sử | 105 | 249+ | 8 |
| Chỉ tính view TikTok | 98 | 16 | 15 |

**Kết luận:**

- Đúng khoảng 90% với cách hiểu "**3 đợt gần nhất có view, view đợt sau thấp hơn đợt trước**".
- Cách "3 đợt được book, tính cả đợt 0 view" bị loại, vì báo thừa 124 KOC.
- Khoảng 20 KOC còn lệch, chủ yếu do dữ liệu ngày lộn xộn. Nhiều booking cũ có ngày đăng **trước** ngày bắt đầu đợt, ví dụ p765 và p33. Vì vậy không xác định được server xếp thứ tự đợt theo ngày nào.
- Cũng có thể server tính `verdicts` từ dữ liệu ở một thời điểm khác. Hiện chưa thể giải thích p768: view 3.048 → 12.800 → 865, không giảm liên tiếp, nhưng server vẫn ghi là giảm.

### Phần vẫn chưa xác minh bằng mã

Phần **Đánh giá book tiếp** nằm trên server. Các chi tiết sau chưa kiểm được:

- Trung vị CPM dùng cho "2 lần trung vị" tính trên tập nào.
- "2 đợt gần nhất" xếp theo ngày nào.
- Cách xác định "View giảm 3 đợt".

Cách kiểm: kéo dữ liệu về, tự tính lại đánh giá cho 953 KOC rồi so với `verdicts` mà API trả về.

---

## 6. Điểm cần nhớ khi so với dashboard "Ngân sách KOC tháng"

1. Web chỉ gợi ý **KOC đã từng book ở tỉnh** và có đánh giá Nên book tiếp hoặc Cân nhắc. KOC mới không có Điểm dự báo, vì mọi thành phần của điểm đều cần lịch sử book.
2. Thứ tự gợi ý là: Đánh giá, rồi Điểm dự báo, rồi chọn lần lượt KOC còn vừa ngân sách, tính theo **giá gần nhất**. Web không có trần 15tr cho mỗi KOC.
3. Trọng số điểm là 40/20/15/10/7,5/7,5, đổi ra percentile trên toàn bộ KOC, và kéo về 50 khi KOC có ít đợt.
4. Muốn ước tính KOC mới từ video thường thì phải giảm: view × ~0,56, share/view × ~0,69.
5. Ngân sách KOC 5,5% tách riêng với Ads FB 1,5%. Chỉ trang Tổng hợp theo tỉnh gộp hai khoản này.
