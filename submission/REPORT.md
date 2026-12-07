# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Quang Minh · Máy:  Colab T4 · Adapter:live do nhóm train
Đường: LogiX  · Model: Qwen3-0.6B 
Repo: K5-L3A-Track3-Day21-VuQuangMinh-2A202603657-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: (https://drive.google.com/drive/folders/1XKvSGlPJLJ587h8D7nqObnX8h68-t3HG?usp=sharing) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): giải thích khái niệm, hướng dẫn chạy, đọc lỗi, hỗ trợ viết REPORT §3–§5 và TEAM.md

## 1 · Mask audit
Trong 1194 token chỉ có 37 token được tính loss, đó là câu gán xe XL-89.
phần tool_response nên bị loại khỏi loss vì model không nên học cách tự viết ra kết quả tool, nếu không thì nó tự bịa ra kết quả tool thay vì chờ kết quả thật, model chỉ viết lệnh gọi tool, rồi chờ backend chạy tool trên DB trả về dữ liệu thật.
mode everything chấm 1194 token, decision chỉ chiếm 3%, phần lớn số token chấm thêm đó là từ system prompt và tool result. model chỉ nên bị chấm bước làm có đúng không chứ không nên được chấm token từ system prompt và tool, nếu chấm cả những phần đó thì không đánh giá đúng năng lực của model.
phần <|im_end|> phải được chấm , vì nếu không chấm thì model sẽ không biết cần thêm <|im_end|> và  khi chạy thật , backend không tách được các phần ra, không biết model đã nói xong chưa, nên model cứ viết tiếp đến giới hạn 160 token mới bị cắt, và phần viết thừa có thể chứa kết quả tool tự bịa.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch (effective batch 8, 130 steps, Colab T4 fp16) · rows: 1040 (supervised 3.08% token) · thời gian: 11.8 phút.
Loss giảm từ 0.6454 (step 5) xuống 0.0046 (step 130), nghĩa là model đã đoán đúng nhiều hơn trên dữ liệu train, nhưng chưa chứng minh được model có học được tốt không, vì có thể nó chỉ học thuộc 1040 bài mẫu. Phải xem pass^k trên dev ở §3 mới kết luận được.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.95 | 3471 |
| regression: contract còn lại (sql) | base → adapted | 0.1667 → 0.15 | |

Kết luận: Có. Trên contract tool, adapter LoRA với prompt zero đạt pass^3 = 0.95, so với 0.25 của base dùng prompt tốt nhất (few-shot), trên cùng 60 task dev với k = 3. Base thua vì ra quyết định sai chứ không phải vì sai định dạng (format = 1.00 ở cả hai bên). Adapter còn rẻ hơn khoảng 4 lần: 3471 so với 14207 token cho mỗi task giải được, vì prompt không cần ví dụ và ít lượt hỏng. Đổi lại phải train một lần (11.8 phút trên T4) và phải kiểm tra regression: trên SQL, contract không được train, pass^3 đổi từ 0.1667 xuống 0.15. Mức chênh này chỉ là 1/60 task, chưa đủ để kết luận có regression khi chỉ có k = 3 và một seed.

## 4 · Export
Chạy lại trên 30 task dev tool đầu tiên (`--limit 30`), k = 3. Điểm "trước export" được script tính lại trên đúng 30 task này, nên là 0.9667 chứ không phải 0.95 của §3 (60 task).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.9667 |
| n21-f16.gguf | 1198.2 | 0.9667 |
| n21-Q8_0.gguf | 639.4 | 0.9667 |
| n21-Q4_K_M.gguf | 396.7 | 0.9333 |

f16 và Q8_0 giữ nguyên pass^3 như trước export. Q4_K_M nhỏ hơn f16 khoảng 3 lần và tụt xuống 0.9333, tức 1/30 task, nhưng pass^1 vẫn là 0.9778, bằng bản trước export. Vì vậy chưa chắc Q4_K_M mất điểm thật, mức chênh này nằm trong dao động của k = 3. Chat template có nằm trong GGUF (4168 ký tự, cùng độ dài với template của Qwen3-0.6B lúc train), và format = 1.00 ở mọi file.

## 5 · Điều chúng tôi chưa chắc
- **Phép đo nhỏ:** 60 task dev mỗi contract (export chỉ đo 30 task), k = 3, temperature 0.7, một seed và một lần train. Các mức chênh 1 task (1/60 ở regression SQL, 1/30 ở Q4_K_M) chưa phân biệt được với dao động ngẫu nhiên.
- **Dev cùng phân phối với train:** task dev không trùng `task_id` với train, nhưng được sinh từ cùng thế giới LogiX (cùng 6 tool, 5 luật, cùng kiểu yêu cầu). pass^3 = 0.95 chưa chứng minh model làm tốt với yêu cầu kiểu khác hay database khác.
- **Loss rất thấp (0.0046):** có thể model đã học thuộc phần nào dữ liệu train. Chưa thử train nhiều seed hay nhiều cấu hình để xem kết quả có ổn định không.
- **Môi trường khác nhau:** CP1 chạy trên Windows CPU. Train, CP3 và CP4 chạy trên Colab T4. CP3 chạy bằng transformers với `--batch 8` (giảm từ 16 vì hết bộ nhớ GPU), còn CP4 chạy bằng llama-server. Hai backend có thể khác nhau ở cách sampling, nên so sánh trước và sau export không hoàn toàn cùng điều kiện.
