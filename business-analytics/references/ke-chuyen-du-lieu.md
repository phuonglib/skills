# Kể chuyện bằng dữ liệu và viết báo cáo

Nguồn: Giáo trình Phân tích kinh doanh, Chương 10 (tổng hợp từ Dykes, Knaflic, Kahneman, InfoCepts, Richardson & Watson); khung và mẫu phỏng theo skill data-storytelling (wshobson/agents), Việt hóa và nối với SOAR.

Dashboard giỏi nói **điều gì** đang xảy ra (What) nhưng thường bất lực trước **vì sao** (Why) và **ta nên làm gì** (How). Lãnh đạo sẽ hỏi: "Vậy thì sao?" Kể chuyện bằng dữ liệu lấp khoảng cách đó.

## 1. Ba trụ cột

| Trụ cột | Vai trò | Thành phần |
|---|---|---|
| Dữ liệu | Bằng chứng | Con số, xu hướng, so sánh — chính xác, đã phân tích |
| Cốt truyện | Ý nghĩa | Bối cảnh, vấn đề, nguyên nhân (đúng mức bằng chứng), hàm ý |
| Trực quan | Rõ ràng | Biểu đồ tinh giản, màu nhấn, tiêu đề hành động |

Giao điểm: Dữ liệu + Cốt truyện = **Giải thích**; Dữ liệu + Trực quan = **Khai sáng**; Cốt truyện + Trực quan = **Thu hút**. Cả ba = **Thay đổi**. Thiếu cốt truyện → báo cáo khô; thiếu dữ liệu → "chém gió".

Vì sao câu chuyện thuyết phục (Kahneman): bảng số dày ép Hệ thống 2 (chậm, logic) → quá tải, hoài nghi. Câu chuyện có cấu trúc + hình ảnh rõ đi qua Hệ thống 1 (nhanh, trực giác). Dùng logic của dữ liệu để xây niềm tin, dùng cấu trúc câu chuyện để thúc hành động — **không** dùng cảm xúc để thay bằng chứng.

## 2. Data story, không phải story with data

- **Story with data:** bắt đầu từ kết luận có sẵn rồi chọn số "chống lưng" (như người say dựa cột đèn để đứng, không để soi đường). Ví dụ: chỉ khoe lượt truy cập +20%, giấu tỷ lệ chuyển đổi −5%.
- **Data story:** bắt đầu từ khám phá khách quan → insight → câu chuyện giải thích nguyên nhân và hậu quả. Ví dụ: doanh thu tháng 8 hụt 15% so với mục tiêu → đào sâu → lỗi thanh toán iOS ngày 12–15/8 → đề xuất hệ thống cảnh báo lỗi tự động.

Nếu dữ liệu không có xung đột, **không bịa xung đột**. Một báo cáo "mọi thứ ổn, đây là ba điều cần theo dõi" vẫn là câu chuyện trung thực.

## 3. Khung bốn bước

**Bước 1 — Bối cảnh (giấy bút, trước phần mềm):**
- **Ai** là khán giả? Họ biết gì, quan tâm gì, có quyền quyết định gì?
- **Cái gì:** muốn họ **làm** gì sau khi xem?
- **Tại sao** họ phải quan tâm **ngay bây giờ**?

**Bước 2 — Đào insight "à ra thế":**
| Fact (khán giả hỏi "vậy thì sao?") | Insight (khán giả nghĩ "ta cần làm X") |
|---|---|
| Doanh số tháng 10 giảm 10%. | Giảm chủ yếu vì đối thủ X khuyến mãi mua-1-tặng-1 ở miền Bắc; khách trung thành miền Nam vẫn chi ổn định. |
| Tỷ lệ chuyển đổi giảm từ 3,06% xuống 1,95%. | Toàn bộ mức giảm nằm ở bước giỏ hàng → thanh toán (40% → 25%); các bước khác gần như không đổi. |
| Lợi nhuận ròng −4%. | Chi phí bảo hành/đổi trả dòng Laptop Gaming cao gấp 4 lần mức cho phép là khoản kéo tụt lớn nhất. |

Insight phải ghi rõ mức bằng chứng (liên hệ / đóng góp / nhân quả). "Vì đối thủ khuyến mãi" chỉ được viết như nhân quả nếu đã loại các giải thích thay thế; nếu chưa, viết "trùng thời điểm và khu vực với đợt khuyến mãi của X".

**Bước 3 — Tinh giản và điều hướng trực quan:** đúng loại biểu đồ, bỏ rác, xám hóa phần bình thường, màu nhấn cho insight, tiêu đề hành động (xem `chon-bieu-do.md`). Dẫn mắt tới insight ở bước 2, không tới mọi con số.

**Bước 4 — Cấu trúc kể (kim tự tháp Freytag):**
```
Mở đầu      → bối cảnh bình thường, mốc so sánh
Xung đột    → vấn đề/cơ hội bất ngờ (có số)
Cao trào    → phát hiện then chốt bằng dữ liệu
Giải quyết  → đề xuất hành động
Kêu gọi     → quyết định cần đưa ra, ai, khi nào
```

Mạch sáu nhịp tương đương: Mồi (insight bất ngờ) → Bối cảnh → Dồn dữ kiện → Phát hiện then chốt → Khuyến nghị → Bước tiếp theo.

## 4. May đo theo khán giả: cùng dữ liệu, ba câu chuyện

Tình huống (giả định): chuỗi bán lẻ điện máy, Q3 doanh thu tăng nhưng lợi nhuận ròng giảm.

| Khán giả | Hình thức | Câu chuyện | Hành động |
|---|---|---|---|
| CEO (chiến lược) | Một con số lớn + thác nước | Lợi nhuận ròng −4%; cột đỏ: bảo hành/đổi trả Laptop Gaming gấp 4 lần mức cho phép | Tạm ngưng nhập dòng này; đàm phán lại chính sách đền bù với nhà cung cấp |
| Trưởng phòng kinh doanh (phân tích) | Dashboard tương tác, phân tán, drill-down | 85% ca đổi trả đến từ Đối tác vận chuyển B trong ngày mưa lớn (đóng gói chống nước kém) | Chuyển đơn giá trị cao sang Đối tác A; xử lý vi phạm hợp đồng với B |
| Quản lý kho (vận hành) | Màn hình màu ngưỡng | "Tỷ lệ sai loại thùng chống sốc tại Băng chuyền 2 vượt 5%!" | Dừng băng chuyền, kiểm vật liệu trước khi xuất kho |

## 5. Mẫu: tóm tắt điều hành (≤1 trang)

Dùng hai mẫu tùy hoàn cảnh.

**Mẫu A: khuyến nghị đứng đầu.** Dùng mặc định khi đã có phương án, theo học liệu `cau-lenh-mau/r-01`; ví dụ hoàn chỉnh ở `vi-du-sau-pho.md`.

```markdown
**Khuyến nghị:** [một câu, động từ hành động, ai làm gì, từ khi nào]
**Vì sao.** (1) [lý do + một con số] (2) [lý do + một con số] (3) [lý do + một con số]
**Về [câu người đọc sẽ hỏi].** [trả lời trước, có số]
**Điều có thể sai.** [giới hạn, hướng sai lệch (phóng đại / đánh giá thấp), cách theo dõi]
**Cần anh/chị quyết định:** [quyết định] trước [hạn chót].
```

≤350 từ; chỉ dùng con số đã có trong kết quả; không thuật ngữ kỹ thuật; không "đột phá", "tối ưu vượt trội".

**Mẫu B: bốn phần theo giáo trình Ch.10.** Dùng khi kết quả còn ở mức mô tả hoặc chưa có phương án:

```markdown
# [Tiêu đề hành động: con số + tác động + bối cảnh]

**Câu hỏi / vấn đề.** [Vấn đề có số, mốc so sánh, nguồn. Câu hỏi quyết định.]

**Vì sao quan trọng với [người đọc].** [Quyết định nào đang chờ; hậu quả nếu không làm gì. Không biệt ngữ, không viết tắt lạ.]

**Kết quả chính.**
- [Phát hiện 1 — con số + phạm vi + mức kết luận]
- [Phát hiện 2]
- [Phát hiện 3]

**Khuyến nghị.** [Hành động cụ thể, ai làm, khi nào, chi phí/nguồn lực; nhánh nếu–thì nếu còn bất định.]

**Giới hạn.** [Dữ liệu bao phủ gì; điều báo cáo KHÔNG khẳng định; dữ liệu cần thêm.]
```

Bài học từ ví dụ Ngân hàng Bolt (giáo trình): tóm tắt đúng cấu trúc nhưng dựa trên 20 quan sát của một khung giờ đông nhất → con số 45% chỉ là ước lượng cho giờ cao điểm thứ Sáu, nên kèm khoảng tin cậy và nói rõ quyết định nào đang chờ dữ liệu cả tuần. Đừng chỉ báo "p = 0,037" — nói nghĩa của nó bằng ngôn ngữ người đọc và quyết định kéo theo.

## 6. Mẫu: báo cáo đầy đủ

1. Tóm tắt quản trị (mục 5)
2. Bối cảnh và câu hỏi (phễu 4 lớp, câu hỏi quyết định, dòng nếu–thì)
3. Dữ liệu (nguồn, đơn vị quan sát, kỳ, làm sạch, bản ghi bị loại)
4. Phương pháp (loại hình phân tích, kỹ thuật, vì sao chọn)
5. Kết quả — mỗi phát hiện: biểu đồ + tiêu đề hành động + diễn giải bằng lời + mức kết luận
6. Các giải thích/phương án đã xét và loại
7. Khuyến nghị chi tiết, đánh đổi, điều kiện, rủi ro
8. Giới hạn và câu hỏi tiếp theo
9. Phụ lục: mọi phân tích đã chạy (kể cả không có ý nghĩa), số cách cắt dữ liệu đã thử, ai đặt hàng phân tích

## 7. Ba khung câu chuyện thường gặp

**Vấn đề – giải pháp** (chẩn đoán → đề xuất)
```
Mồi:        "[Mất/được X đồng mỗi năm vì …]"
Bối cảnh:   chỉ số hiện tại vs chuẩn (ngành, mục tiêu)
Vấn đề:     mẫu hình trong dữ liệu (phân rã: ở đâu, nhóm nào, khi nào)
Phát hiện:  [biểu đồ] insight then chốt + mức bằng chứng
Giải pháp:  2–3 hành động
Tác động:   ước tính dạng khoảng + giả định + thời gian hoàn vốn
Đề nghị:    quyết định/ngân sách cụ thể
```

**Xu hướng** (mô tả theo thời gian)
```
Điểm xuất phát → Điều gì đã thay đổi (dòng thời gian) → Trước/sau (bảng chỉ số, % thay đổi)
→ Phát hiện then chốt (đúng mức: "cùng thời điểm", "đóng góp", không tự nhận nhân quả)
→ Hướng tiếp theo + chỉ tiêu
```

**So sánh phương án** (đề xuất)
```
Câu hỏi: chọn A hay B?
Bảng tiêu chí: | Tiêu chí | Trọng số | Điểm A | Điểm B |  (ghi nguồn trọng số)
Khuyến nghị + vì sao
Độ nhạy: đổi trọng số nào thì kết luận đảo?
Rủi ro và cách giảm
```

## 8. Mẫu: một trang báo cáo tháng (MBR)

```markdown
# Báo cáo tháng [MM/YYYY]: [tiêu đề hành động]

## Chỉ số chính
| Chỉ số | Giá trị | vs mục tiêu | vs kỳ trước | Xu hướng 12 tháng |
|---|---|---|---|---|

## Điều đang tốt (≤3)
## Điều cần chú ý (≤3)
## Phân rã điều cần chú ý nhất   (biểu đồ nhỏ + 2 câu, đúng mức bằng chứng)
## Khuyến nghị (≤3, có người phụ trách)
## Trọng tâm tháng tới
## Giới hạn & ghi chú dữ liệu
```

## 9. Mạch slide (7 trang)

1. **Tiêu đề hành động** — một câu kết luận chính
2. **Bối cảnh** — hiện trạng, mốc so sánh, khoảng cách
3. **Phát hiện** — dữ liệu cho thấy gì, điều bất ngờ
4. **Đào sâu** — phân rã, phân khúc, mức bằng chứng
5. **Khuyến nghị** — hành động, nguồn lực, lịch
6. **Tác động** — kết quả kỳ vọng (dạng khoảng), rủi ro
7. **Đề nghị** — quyết định cần ngay, ai, khi nào

Kỹ thuật **bóc lớp dần** (progressive reveal): slide 1 "doanh thu đang tăng" (một đường) → slide 2 "nhưng tốc độ chậm lại" (thêm tốc độ tăng) → slide 3 "do một phân khúc" (thêm phân khúc) → slide 4 "phân khúc đó đang bão hòa" → slide 5 "cần phân khúc mới".

Mỗi slide một thông điệp; tiêu đề slide = thông điệp (đọc riêng các tiêu đề phải ra được câu chuyện).

## 10. Cụm từ chuyển ý

- Dẫn dắt: "Điều này khiến ta hỏi tiếp…", "Khi đào sâu hơn…", "Mẫu hình rõ ra khi…", "Đặt cạnh đó…"
- Đưa insight: "Dữ liệu cho thấy…", "Điều bất ngờ là…", "Điểm đảo chiều xuất hiện khi…", "Phát hiện then chốt là…"
- Sang hành động: "Từ phát hiện này…", "Dựa trên phân tích…", "Khuyến nghị của chúng tôi là…"

Cẩn trọng với "cho thấy", "do", "nhờ", "đã giúp", "dẫn đến": đó là từ nhân quả — chỉ dùng khi bằng chứng đạt mức nhân quả.

## 11. Nói về bất định

- Nêu giới hạn: "Với cỡ mẫu 500 quan sát…", "Tương quan chặt nhưng chưa đủ để kết luận nhân quả vì…", "Xu hướng này đúng cho [phân khúc], nhưng [lưu ý]…"
- Dùng khoảng: "Tác động ước tính 400–600 triệu đồng", "Cải thiện 15–20% (khoảng tin cậy 95%)", "Kịch bản tốt: X; thận trọng: Y".
- Phân biệt khoảng tin cậy (cho trung bình) với khoảng dự đoán (cho một quan sát mới).
- Điều chỉnh giọng theo bằng chứng: câu dựa trên thử nghiệm A/B và câu dựa trên tương quan không được nghe chắc chắn như nhau.

## 12. Nên và không nên

**Nên:** bắt đầu bằng "vậy thì sao"; quy tắc ba (ba điểm, ba so sánh); cho dữ liệu tự nói qua hình; nối với mục tiêu của khán giả; kết bằng hành động rõ.

**Không nên:** đổ dữ liệu; chôn insight ở cuối; dùng biệt ngữ của người phân tích; mở đầu bằng phương pháp (bối cảnh trước, phương pháp sau); quên câu chuyện — con số cần ý nghĩa; dựng cao trào khi dữ liệu không có.
