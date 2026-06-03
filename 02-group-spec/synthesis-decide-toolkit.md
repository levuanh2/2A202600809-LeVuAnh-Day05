# Toolkit — Long Châu AI: Từ Evidence Đến Build Slice

## 0. Tổng quan sản phẩm

### Product/app đã chọn

**Long Châu AI — Trợ lý đọc đơn thuốc**

Đây là chatbot AI tích hợp trong app Long Châu, giúp người dùng chụp hoặc upload ảnh đơn thuốc sau khi đi khám. AI đọc đơn thuốc, giải thích từng thuốc bằng ngôn ngữ dễ hiểu, tạo nhắc uống thuốc và chuyển sang dược sĩ/bác sĩ khi gặp tình huống rủi ro.

### User chính

Người dùng/bệnh nhân vừa đi khám, nhận đơn thuốc từ bác sĩ và chuẩn bị mua hoặc uống thuốc theo đơn.

### Pain point chính

Người dùng nhận đơn thuốc nhưng quên hoặc không hiểu từng thuốc có tác dụng gì, uống lúc nào, cần lưu ý gì. Họ thường phải tự Google từng tên thuốc, mất thời gian, dễ đọc sai thông tin hoặc bị quá tải vì thông tin y tế quá chuyên môn.

---

## 1. Gom evidence thành cụm

Gom theo **workflow/pain**, không gom theo tên feature.

### Cụm 1 — Không hiểu đơn thuốc sau khi khám

**Evidence:**

- Người dùng nhận đơn thuốc có tên thuốc tiếng Latin hoặc viết tắt như Amoxicillin, Metformin, Omeprazole.
- Người dùng không hiểu công dụng từng thuốc.
- Người dùng phải tự Google hoặc hỏi lại dược sĩ.
- Tờ hướng dẫn sử dụng thuốc quá dài, nhiều thuật ngữ chuyên môn.

**Pain:**

User không thiếu thông tin, nhưng thông tin hiện tại không accessible với người bình thường. Họ cần một cách "dịch" đơn thuốc sang ngôn ngữ dễ hiểu.

---

### Cụm 2 — Không biết uống thuốc đúng cách

**Evidence:**

- Người dùng không biết thuốc uống trước hay sau ăn.
- Không biết thuốc nào cần uống cách nhau bao lâu.
- Không biết thuốc nào là thuốc chính, thuốc nào là thuốc hỗ trợ.
- Có trường hợp bỏ liều vì không nhớ lịch uống.

**Pain:**

User cần hiểu cách dùng thuốc theo đúng đơn, không chỉ cần biết tên thuốc.

---

### Cụm 3 — Tự Google mất thời gian và rủi ro hiểu sai

**Evidence:**

- User tự tìm từng tên thuốc trên Google.
- Kết quả trả về quá nhiều nguồn, nhiều nội dung chuyên môn.
- User không biết nguồn nào đáng tin.
- Có nguy cơ đọc nhầm thuốc hoặc hiểu sai công dụng.

**Pain:**

User cần câu trả lời ngắn, dễ hiểu, cá nhân hóa theo đúng đơn thuốc của mình.

---

### Cụm 4 — OCR/AI có thể đọc sai tên thuốc

**Evidence:**

- Đơn thuốc viết tay có thể mờ, thiếu sáng, chữ bác sĩ khó đọc.
- OCR có thể nhầm các tên thuốc gần giống nhau.
- Ví dụ rủi ro: Metformin bị đọc nhầm thành Metronidazole.

**Pain/risk:**

Đọc sai tên thuốc là failure mode nguy hiểm nhất, vì có thể khiến user hiểu sai hoặc dùng sai thuốc.

---

### Cụm 5 — Reminder là nhu cầu thật

**Evidence:**

- User có thể quên uống thuốc đúng giờ.
- Với thuốc kháng sinh hoặc thuốc điều trị dài ngày, bỏ liều có thể ảnh hưởng hiệu quả điều trị.
- App reminder như Medisafe giải quyết được nhắc uống thuốc, nhưng user phải nhập tay từng thuốc.

**Pain:**

Reminder nên nằm trong build slice chính, vì nó nối trực tiếp từ việc đọc đơn thuốc sang hành động dùng thuốc đúng giờ.

---

## 2. Insight

### Insight chính

```text
Người dùng vừa nhận đơn thuốc không chỉ cần biết tên thuốc trong đơn.
Họ thật ra cần sự an tâm rằng mình hiểu đúng và dùng đúng thuốc,
vì nhiều evidence cho thấy họ không hiểu tên thuốc, không biết cách uống,
phải tự Google từng thuốc và có thể quên liều sau khi rời phòng khám.
```

### Insight rút gọn để đưa vào slide/demo

```text
User không chỉ cần mua thuốc theo đơn.
Họ cần hiểu đơn thuốc đủ rõ để dùng đúng và an tâm,
vì sau khi rời phòng khám họ thường không nhớ thuốc dùng để làm gì,
không biết hỏi ai ngay và phải tự Google với rủi ro hiểu sai.
```

---

## 3. Opportunity

```text
Cơ hội là dùng AI để augment việc đọc và hiểu đơn thuốc:
AI đọc ảnh đơn thuốc, giải thích từng thuốc bằng ngôn ngữ dễ hiểu
và tạo nhắc uống thuốc,
giúp user hiểu nhanh đơn thuốc và dùng thuốc đúng giờ,
trong khi vẫn kiểm soát rủi ro bằng bước xác nhận tên thuốc bắt buộc,
confidence check và chuyển sang dược sĩ/bác sĩ khi AI không chắc hoặc đơn có thuốc nguy hiểm.
```

### Vì sao là AI augment / conditional automation?

- AI có thể tự động làm các bước hẹp như OCR, parse đơn thuốc, tóm tắt công dụng, tạo reminder.
- Nhưng trong lĩnh vực sức khỏe, AI không nên tự quyết định thay bác sĩ/dược sĩ.
- Với các case mơ hồ hoặc rủi ro cao, hệ thống phải chuyển sang human.

---

## 4. Chọn build slice

### Build slice chốt cho Day 06

```text
Cho bệnh nhân vừa nhận đơn thuốc và không hiểu rõ nội dung,
prototype sẽ dùng AI để đọc ảnh đơn thuốc bằng OCR + LLM,
hiển thị danh sách thuốc để user xác nhận,
sau đó giải thích từng thuốc bằng ngôn ngữ thông thường,
trả lời câu hỏi theo đúng đơn thuốc đó,
tạo reminder uống thuốc trước 1h nếu đơn có lịch uống cụ thể,
và xử lý trường hợp OCR không chắc hoặc thuốc nguy hiểm bằng cách
yêu cầu user xác nhận/chụp lại hoặc gợi ý hỏi dược sĩ/bác sĩ.
```

### Demo slice trong 3–5 phút

Demo nên đi theo path nhỏ nhất:

```text
User mở app Long Châu
→ Bấm "Hỏi về đơn thuốc"
→ Upload/chụp ảnh đơn thuốc mẫu
→ AI OCR ra 3 thuốc
→ User xác nhận danh sách thuốc
→ User hỏi: "Thuốc này dùng để làm gì?"
→ AI giải thích từng thuốc ngắn gọn
→ AI phát hiện có lịch uống sáng/chiều/tối
→ AI đề nghị tạo reminder trước 1h
→ User đồng ý
→ Hiển thị tóm tắt đơn thuốc + reminder
```

---

## 5. Check build slice theo 5 câu hỏi

| Câu hỏi | Trả lời | Đạt chưa? |
|---|---|---|
| User cụ thể chưa? | Bệnh nhân 18–60 tuổi, vừa khám xong, cầm đơn thuốc 2–5 loại, không có nền tảng y tế. | Đạt |
| Task đủ hẹp chưa? | Upload ảnh đơn thuốc → OCR → xác nhận → hỏi thuốc dùng để làm gì → tạo reminder. Demo được trong 3–5 phút. | Đạt |
| AI decision rõ chưa? | AI đọc đơn, phân loại thông tin thuốc, giải thích bằng ngôn ngữ thường, đề xuất reminder, escalate khi rủi ro. | Đạt |
| Failure path rõ chưa? | OCR đọc sai Metformin thành Metronidazole hoặc ảnh mờ confidence thấp. | Đạt |
| Có evidence không? | Có self-use, quan sát user, competitor như Medisafe/Thuốc hay và workflow hiện tại phải tự Google. | Đạt |

---

## 6. Quyết định: giữ, giảm scope, hay đổi hướng?

### Quyết định

**Giữ domain Healthcare / đơn thuốc, nhưng giảm scope xuống một flow nhỏ.**

Không build chatbot y tế tổng quát. Không build hệ thống tư vấn bệnh. Không build tra cứu tất cả thuốc. Chỉ build một slice:

```text
Đọc một đơn thuốc mẫu
→ giải thích thuốc trong đơn
→ tạo reminder
→ test failure OCR sai hoặc không chắc
```

### Những phần đưa vào backlog

- Database thuốc Việt Nam đầy đủ.
- Nhận dạng chữ viết tay bác sĩ độ chính xác cao.
- Kiểm tra tương tác thuốc phức tạp.
- Lịch sử đơn thuốc theo thời gian.
- Kết nối trực tiếp với hệ thống đặt lịch bệnh viện.
- Hỗ trợ nhiều ngôn ngữ.
- Cá nhân hóa theo bệnh nền/dị ứng.
- Kết nối kho thuốc Long Châu để mua thuốc tự động.

---

## 7. Câu chốt cuối

```text
Dựa trên evidence từ self-use, quan sát người dùng sau khi nhận đơn thuốc
và competitor như app reminder thuốc,
nhóm sẽ build prototype slice "Long Châu AI — Trợ lý đọc đơn thuốc",
cho bệnh nhân vừa khám xong và không hiểu rõ đơn thuốc,
để giải quyết pain phải tự Google từng tên thuốc, không biết cách uống
và dễ quên liều,
bằng cách AI đọc đơn thuốc, giải thích từng thuốc bằng ngôn ngữ dễ hiểu,
tạo reminder uống thuốc,
và sẽ test failure path OCR đọc nhầm Metformin thành Metronidazole
hoặc ảnh đơn thuốc mờ khiến AI không đủ tự tin.
```

---

## Backlog

Những thứ **không build trong Day 06**:

- Database thuốc Việt Nam đầy đủ.
- OCR chữ viết tay bác sĩ chuyên sâu.
- Tự động kiểm tra tương tác thuốc phức tạp.
- Cá nhân hóa theo hồ sơ bệnh án, dị ứng, bệnh nền.
- Lưu lịch sử đơn thuốc theo thời gian.
- Kết nối trực tiếp với dược sĩ Long Châu thật.
- Kết nối booking bác sĩ/bệnh viện thật.
- Tự động đặt mua thuốc từ đơn.
- Hỗ trợ đa ngôn ngữ.
- Dashboard cho dược sĩ review ca nguy hiểm.
- Tích hợp bảo hiểm/y bạ điện tử.
- Kiểm chứng lâm sàng câu trả lời AI.
