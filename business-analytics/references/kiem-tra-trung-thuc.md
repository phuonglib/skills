# Kiểm tra trung thực trước khi giao báo cáo

Nguồn: Giáo trình Phân tích kinh doanh, Chương 1 (ba trách nhiệm), Chương 5 (giới hạn kết luận), Chương 6 (quy trình hỏi–tính–đối chiếu–diễn giải), Chương 10 (áp lực làm báo cáo lệch, AI ở bước báo cáo).

## 1. Ba trách nhiệm của nhà phân tích

| Trách nhiệm | Vi phạm điển hình | Kiểm |
|---|---|---|
| Giả định minh bạch | Chọn mẫu để ra kết quả mong muốn ("84% khách doanh nhân thích chúng tôi" — chỉ hỏi khách của hãng) | Kết luận có vượt ra ngoài tập dữ liệu không? |
| Kết quả tái lập được | Không ai dựng lại được con số từ dữ liệu gốc | Có công thức/mã/truy vấn cho từng con số không? |
| Diễn giải hợp lệ | Tương quan trình bày như nhân quả; biến đại diện mang thiên kiến | Câu chữ có mạnh hơn bằng chứng không? |

AI có thể làm nhanh cả bốn bước SOAR, nhưng ba trách nhiệm này vẫn mang tên một con người.

## 2. Quy trình hỏi – tính – đối chiếu – diễn giải

1. **Hỏi (người):** câu hỏi kèm đơn vị quan sát, cấp gộp, kỳ so sánh, định nghĩa từng chỉ số (doanh thu có gồm đơn hủy, thuế không?).
2. **Tính (AI viết, người chạy):** AI viết công thức/mã; chạy trên dữ liệu thật. **Không chép con số do AI "đọc ra" từ tệp.**
3. **Đối chiếu (người):** so ít nhất một **con số kiểm soát** với nguồn độc lập (tổng doanh thu khớp sổ kế toán, số khách khớp CRM). Lệch → dừng, tìm nguyên nhân.
4. **Diễn giải (AI viết nháp, người sửa):** chỉ từ bảng đã đối chiếu; theo luật mức kết luận của loại hình.

Khi skill này được dùng mà người dùng chưa cung cấp dữ liệu: dựng công thức/mã và khung báo cáo với ô `[…]`, **không** điền số giả như thể số thật.

## 3. Bảng kiểm từng câu

Với bản nháp có số liệu hoặc kết luận, lập bảng — mỗi câu một dòng:

| Câu | Con số & vị trí trong bảng kết quả gốc | Loại hình & mức kết luận | Đánh giá | Viết lại đúng mức |
|---|---|---|---|---|
| … | … hoặc "không tìm thấy" | liên hệ / đóng góp / nhân quả / dự đoán / đề xuất | đúng mức · mạnh hơn bằng chứng · thiếu nguồn · con số lệch | … |

Ví dụ:
- Bản nháp: "Chương trình khách hàng thân thiết **đã giúp** doanh thu tăng 12%." Bằng chứng: so sánh trước–sau. → **Mạnh hơn bằng chứng** ("đã giúp" là nhân quả). Viết lại: "Doanh thu tăng 12% trong sáu tháng kể từ khi triển khai chương trình; phân tích hiện có chưa tách được phần tăng do chương trình."
- Bảng gốc 11,6%: "gần 12%" → đúng; "hơn 12%" → **con số lệch**.

Có thể nhờ AI lập bảng này với vai **biên tập viên kiểm tra sự thật** (không viết lại cho hay hơn, chỉ kiểm), nhưng việc đối chiếu số với bảng gốc vẫn phải tự làm — AI kiểm tra cũng có thể đọc nhầm.

## 4. Ba biến đổi tinh vi của con số

Soi kỹ khi bản nháp qua nhiều vòng sửa (đặc biệt có AI):
1. **Làm tròn trôi:** 11,6% → "gần 12%" → "12%" → "hơn 12%".
2. **Đổi đơn vị:** triệu ↔ tỷ; nghìn ↔ đơn vị; % ↔ điểm phần trăm.
3. **Đổi kỳ so sánh:** so với quý trước ↔ so với cùng kỳ năm trước; "quý này" = cả quý hay đến hôm nay?

## 5. Cạm bẫy khi dùng AI ở bước báo cáo

- **Giọng chắc chắn đồng đều:** câu dựa trên A/B test và câu dựa trên tương quan nghe y hệt nhau. Phải điều chỉnh giọng theo bằng chứng.
- **Câu chuyện đẹp hơn dữ liệu:** được nhờ "kể chuyện", AI sẽ dựng xung đột và cao trào kể cả khi dữ liệu không có.
- **Biểu đồ đúng số, sai cảm nhận:** trục cắt, màu gợi phân nhóm không tồn tại.
- **Con số từ trợ lý hội thoại chưa phải số đã kiểm:** chỉ dùng khi thấy được truy vấn, bộ lọc, khoảng thời gian; với số đi vào quyết định, kiểm lại bằng bảng xoay.
- **Mất dấu nguồn gốc:** giữ nhật ký — câu nào người viết, câu nào máy viết, số nào đã đối chiếu.

## 6. Hai áp lực làm báo cáo lệch

- **Báo cáo chọn lọc** (giống thiên kiến công bố): chỉ đưa kết quả hợp ý. Chống: phụ lục ghi mọi phân tích đã chạy, kể cả không có ý nghĩa; nói rõ đã thử bao nhiêu cách cắt dữ liệu.
- **Thiên kiến tài trợ:** kết luận uốn theo người đặt hàng (dạng hay gặp: bộ phận phụ trách dự án tự đánh giá dự án). Chống: ghi ai đặt hàng; chốt câu hỏi, chỉ số, phương pháp **trước** khi xem kết quả; quyết định lớn thì mời người không có lợi ích liên quan phản biện.

Câu tự hỏi trước khi gửi: **ta đang trình bày để người đọc hiểu đúng hay để họ đồng ý?**

## 7. Bẫy thống kê hay lọt vào báo cáo

- **Trung bình khi có ngoại lai/dữ liệu lệch:** báo kèm trung vị; chênh lệch lớn giữa hai số tự nó là thông tin.
- **Nghịch lý Simpson:** con số gộp đảo chiều so với từng nhóm → đọc từng ô trước khi đọc lề; nêu cấp gộp.
- **Giá trị p bị đọc như xác suất giả thuyết đúng;** "có ý nghĩa thống kê" với dữ liệu lớn không có nghĩa là quan trọng về kinh doanh → báo kèm độ lớn hiệu ứng và khoảng tin cậy.
- **Thiên kiến sống sót:** chỉ số trên "khách còn hoạt động" chỉ nói về người ở lại.
- **Mẫu nhỏ, lệch thời điểm:** nêu cỡ mẫu và khung thời gian lấy mẫu.
- **Ngoại lai ≠ bất thường ≠ gian lận:** ghi đúng nhãn cho tới khi đã kiểm.
- **Số liệu "lan truyền" không nguồn** (60.000 lần, 90% thông tin là thị giác, 22 lần dễ nhớ hơn…): không dùng. Hỏi nguồn mọi con số, kể cả con số về chính nghề phân tích.

## 8. Phân công người – AI ở bước báo cáo

| Việc | AI làm | Người kiểm | Người quyết |
|---|---|---|---|
| Thông điệp, khán giả | Gợi ý cách đóng khung cho từng khán giả | Thông điệp có trả lời câu hỏi quyết định không | Thông điệp chính |
| Biểu đồ, dashboard | Sinh biểu đồ, gợi ý bố cục | Danh sách kiểm tra biểu đồ | Hình nào vào báo cáo |
| Viết nháp | Tóm tắt, báo cáo, câu chuyện | Từng câu: nguồn số, mức kết luận | Bản cuối |
| Phát hành | Dịch, alt text, đổi giọng | Đối chiếu lần cuối các số chính | Người ký tên chịu trách nhiệm |

## 9. Khối "Giới hạn của báo cáo này" (luôn đính kèm)

```markdown
**Giới hạn của báo cáo này**
- Dữ liệu: [nguồn, kỳ, đơn vị quan sát, % bản ghi bị loại, cỡ mẫu]
- Mức kết luận: [mô tả / liên hệ / đóng góp / nhân quả / dự đoán (sai số ngoài mẫu …) / đề xuất (giả định …)]
- Báo cáo KHÔNG khẳng định: [vd. nguyên nhân của mức giảm; kết quả ngoài khu vực X]
- Cần thêm để kết luận mạnh hơn: [dữ liệu / thử nghiệm / thời gian]
```

## 10. Câu lệnh mẫu: nhờ AI kiểm mức chắc chắn của bản nháp

```
Vai trò. Bạn là biên tập viên kiểm tra sự thật của một báo cáo phân tích. Không viết lại cho hay hơn; chỉ kiểm.
Đầu vào. Bản nháp: [dán]. Bảng kết quả phân tích mà bản nháp dựa vào: [dán]. Các phép phân tích đã làm: [vd. so sánh trước–sau; hồi quy; thử nghiệm A/B].
Yêu cầu. Lập bảng, mỗi câu có số liệu hoặc kết luận là một dòng: câu | con số và vị trí trong bảng kết quả (ghi "không tìm thấy" nếu không có) | loại hình và mức kết luận (liên hệ, đóng góp, nhân quả, dự đoán, đề xuất) | đánh giá: đúng mức / mạnh hơn bằng chứng / thiếu nguồn / con số lệch | cách viết lại đúng mức. Chú ý: làm tròn khác bảng gốc, đổi đơn vị, đổi kỳ so sánh, và từ ngữ nhân quả như "nhờ", "do", "đã giúp".
```
