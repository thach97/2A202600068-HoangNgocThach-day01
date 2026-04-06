# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

gpt4o_response: Temperature controls the randomness of the model's output by adjusting the probability distribution of the next word, while top_p (nucleus sampling) limits the selection to a subset of words that collectively have a cumulative probability above a certain threshold, ensuring more coherent results.
mini_response: Temperature controls the randomness of predictions by scaling the logits before applying softmax, while top_p (nucleus sampling) limits the selection to the most probable tokens whose cumulative probability exceeds a specified threshold, promoting diversity in generated outputs.
gpt4o_latency: 4.24427904188633
mini_latency: 1.9956594165414572
gpt4o_cost_estimate: 0.0005733333333333334
mini_cost_estimate: 2.9599999999999998e-05
---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> *Câu trả lời của bạn*
Tôi thấy khi tăng temperature thì latency giảm. Ngoài ra nội dung của temperature = 0.0, 0.5 và 1.0 là tương đồng với nhau còn 1.5 thì cho nội dung hoàn toàn khác.
**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> *Câu trả lời của bạn*
Theo tôi, đây là bài toán trade off, tôi sẽ để temperature = 1.0, vì để so sánh với 0.0, 0.5 thì latency thấp hơn rõ rệt và có nội dung tương đương.
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*
GPT-4o đắt gấp gần 17 lần GPT-4o-mini.
**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
Trong các lĩnh vực như tài chính ngân hàng thì chi phí cao hơn của GPT-4o là xứng đáng, vì nếu thông tin sai lệch thì hậu quả sẽ cao hơn nhiều so với chi phí phải trả cho model tốt hơn.
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Câu trả lời của bạn*
Streaming khi người dùng cần tương tác liên tục thời gian thực như chatbot, trợ lý ảo và non-streaming khi người dùng cần kết quả hoàn chỉnh trước khi xử lý tiếp, non-streaming cũng giúp code đơn giản hơn và dễ debug lỗi.

## Danh Sách Kiểm Tra Nộp Bài
- [v] Tất cả tests pass: `pytest tests/ -v`
- [v] `call_openai` đã triển khai và kiểm thử
- [v] `call_openai_mini` đã triển khai và kiểm thử
- [v] `compare_models` đã triển khai và kiểm thử
- [v] `streaming_chatbot` đã triển khai và kiểm thử
- [v] `retry_with_backoff` đã triển khai và kiểm thử
- [v] `batch_compare` đã triển khai và kiểm thử
- [v] `format_comparison_table` đã triển khai và kiểm thử
- [v] `exercises.md` đã điền đầy đủ
- [v] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
