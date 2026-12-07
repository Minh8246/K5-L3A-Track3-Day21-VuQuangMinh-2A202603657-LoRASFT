# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

<!-- 3–5 câu: phần nào bị loại, vì sao tool result không được tính loss, điều gì xảy ra nếu dùng mode "everything". -->
Trong 1194 token chỉ có 37 token được tính loss, đó là câu gán xe XL-89.
phần tool_response nên bị loại khỏi loss vì model không nên học cách tự viết ra kết quả tool, nếu không thì nó tự bịa ra kết quả tool thay vì chờ kết quả thật, model chỉ viết lệnh gọi tool, rồi chờ backend chạy tool trên DB trả về dữ liệu thật.
mode everything chấm 1194 token, decision chỉ chiếm 3%, phần lớn số token chấm thêm đó là từ system prompt và tool result. model chỉ nên bị chấm bước làm có đúng không chứ không nên được chấm token từ system prompt và tool, nếu chấm cả những phần đó thì không đánh giá đúng năng lực của model.
phần <|im_end|> phải được chấm , vì nếu không chấm thì model sẽ không biết cần thêm <|im_end|> và  khi chạy thật , backend không tách được các phần ra, không biết model đã nói xong chưa, nên model cứ viết tiếp đến giới hạn 160 token mới bị cắt, và phần viết thừa có thể chứa kết quả tool tự bịa.