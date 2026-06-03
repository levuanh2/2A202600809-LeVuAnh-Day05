# Evidence Pack — Long Châu AI Đọc Đơn Thuốc

## 1. Nhóm và track

**Tên nhóm:** Long Châu AI Team  
**Track:** Healthcare / AI Product  
**Product/app đã chọn:** Long Châu AI — Chatbot đọc đơn thuốc  
**Build slice đang nghĩ:** Chatbot đọc ảnh đơn thuốc bằng OCR + LLM, giải thích từng thuốc theo ngôn ngữ thông thường, tạo nhắc uống thuốc trước 1h, gợi ý hỏi dược sĩ/bác sĩ nếu đơn có thuốc nguy hiểm hoặc AI không chắc.

---

## 2. Self-use evidence

Nhóm tự dùng app/workflow và ghi lại điểm gãy.

| Observation | Screenshot/link | Path liên quan | Điều học được |
|---|---|---|---|
| Nhận đơn thuốc sau khám, thấy tên thuốc tiếng Latin/viết tắt như Amoxicillin, Metformin, Omeprazole nhưng không hiểu công dụng. | Đơn thuốc thực tế sau khám/phòng mạch. | Failure | User không thiếu thông tin, họ thiếu cách dịch thông tin y tế sang ngôn ngữ hàng ngày. |
| Không biết thuốc uống trước hay sau ăn, đọc tờ hướng dẫn nhưng quá dài và chuyên môn. | Tờ hướng dẫn sử dụng thuốc. | Failure | Thông tin có nhưng khó tiếp cận, cần format Q&A ngắn gọn theo đúng đơn của user. |
| Quên uống thuốc đúng giờ, phát hiện sau khi bỏ 2–3 liều. | Trải nghiệm cá nhân khi dùng thuốc nhiều ngày. | Failure | Reminder là nhu cầu thực, không phải nice-to-have. |
| Đơn thuốc viết tay mờ, chữ xấu, không đọc được tên thuốc. | Đơn thuốc viết tay. | Low-confidence | OCR sẽ gặp khó với chữ viết tay, cần bước xác nhận bắt buộc trước khi AI giải thích. |

---

## 3. User / review / social evidence

Nguồn có thể là review App Store/Play, group, comment, phỏng vấn nhanh, hoặc nguồn public khác.

| Quote / review / observation | Nguồn | User là ai? | Pain/failure mode |
|---|---|---|---|
| "Bác sĩ kê đơn xong ra về, mình cầm tờ giấy mà chẳng hiểu gì, về nhà tự tra Google thôi." | Quan sát/phỏng vấn nhanh sau khám. | Bệnh nhân 30–50 tuổi, không có nền tảng y tế. | Phải tự tra cứu thông tin y tế không chuyên môn, rủi ro hiểu sai. |
| "Uống thuốc mãi không khỏi, sau mới biết mình bỏ liều nhiều lần vì quên." | Chia sẻ trong group sức khỏe cộng đồng. | Bệnh nhân dùng kháng sinh hoặc thuốc điều trị dài ngày. | Bỏ liều làm giảm hiệu quả điều trị, thiếu hệ thống nhắc nhở. |
| "Đọc tờ hướng dẫn thuốc không hiểu gì, toàn chữ chuyên môn." | Trải nghiệm cá nhân nhóm. | Người dùng phổ thông khi mua thuốc. | Tài liệu thuốc không viết cho người thường, cần giải thích cá nhân hóa. |

> Đây là giả định dựa trên trải nghiệm cá nhân và quan sát. Nhóm nên kiểm bằng phỏng vấn nhanh 3 bệnh nhân trước checkpoint M1 Day 06.

---

## 4. Competitor / analog evidence

| App / mô hình tham khảo | Họ xử lý task này thế nào? | Pattern học được | Có áp dụng trong 1 ngày không? |
|---|---|---|---|
| Medisafe | Nhắc uống thuốc theo lịch user tự nhập, không đọc đơn, không giải thích đơn thuốc. | Reminder UX tốt nhưng friction cao vì user phải nhập tay từng thuốc. | Có, học UX reminder và bỏ bước nhập tay bằng OCR. |
| Thuốc hay / app tra cứu thuốc | Tra cứu thông tin thuốc theo tên, user tự tìm. | Database thuốc phong phú nhưng không cá nhân hóa theo đơn cụ thể. | Có, học cách format thông tin thuốc dễ đọc. |
| Ada Health | Symptom checker, hỏi triệu chứng và gợi ý khả năng bệnh. | Context khác: trước chẩn đoán, không phải sau khi nhận đơn thuốc. | Không áp dụng trực tiếp. |
| Google Search | User tự nhập từng tên thuốc để tra. | Dễ tiếp cận nhưng quá nhiều nguồn, khó biết nguồn nào đúng. | Có, dùng làm baseline để chứng minh AI tiết kiệm thời gian. |

---

## 5. Evidence → Insight

```text
Evidence nổi bật nhất:
Người dùng sau khi khám cầm đơn thuốc về nhà nhưng không hiểu tên thuốc,
không rõ cách uống và không có hệ thống nhắc nhở.
Họ phải tự Google hoặc gọi lại bác sĩ/dược sĩ.

Insight:
User không chỉ gặp vấn đề không biết tên thuốc.
Thật ra họ cần sự an tâm rằng mình đang uống đúng thuốc, đúng cách, đúng giờ,
và cần một nguồn giải thích đáng tin hơn việc tự đọc nhiều kết quả Google.

Opportunity:
AI có thể giúp bằng cách đọc đơn thuốc bằng OCR,
trả lời câu hỏi cá nhân hóa theo đúng đơn của user,
tạo lịch nhắc uống thuốc,
và escalate chuyên gia khi đơn vượt ngưỡng an toàn.
```

---

## 6. Evidence đổi SPEC như thế nào?

- [x] Đổi user chính.
- [x] Đổi pain statement.
- [x] Đổi build slice.
- [x] Đổi Auto/Aug decision.
- [x] Đổi 4 paths.
- [x] Đổi failure mode.
- [x] Đổi owner/test plan.

Ghi rõ 1-2 thay đổi quan trọng:

```text
Trước evidence, nhóm có thể định xây chatbot tra cứu thông tin thuốc chung chung:
user gõ tên thuốc → AI giải thích.

Sau evidence, nhóm đổi thành:
user upload ảnh đơn thuốc → AI đọc toàn bộ đơn → user xác nhận tên thuốc
→ AI giải thích cá nhân hóa theo đúng đơn đó → tạo reminder.

Lý do:
Tra cứu chung đã có Google và app tra cứu thuốc.
Điểm khác biệt thật sự là đọc đúng đơn của user và kết nối với hành động:
xác nhận, giải thích, nhắc uống thuốc, chuyển dược sĩ khi rủi ro.
```
