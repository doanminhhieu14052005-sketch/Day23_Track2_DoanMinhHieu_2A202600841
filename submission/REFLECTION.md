# Day 23 Lab Reflection

> Fill in each section. Grader reads the "What I'd change" paragraph closest.

**Student:** ĐoanMinhHieu_2A202600841
**Submission date:** _2026-06-29_
**Lab repo URL:** [_public GitHub URL_](https://github.com/doanminhhieu14052005-sketch/Day23_Track2_DoanMinhHieu_2A202600841.git)

---

## 1. Hardware + setup output

Paste output of `python3 00-setup/verify-docker.py`:

```
Docker:        OK  (29.5.3)
Compose v2:    OK  (5.1.4)
RAM available: 7.36 GB (OK)
Ports free:    OK
Report written: E:\VINAI\Day23-Track2-Observability-Lab\00-setup\setup-report.json
```

---

## 2. Track 02 — Dashboards & Alerts

### 6 essential panels (screenshot)

Drop `submission/screenshots/dashboard-overview.png`.

### Burn-rate panel

Drop `submission/screenshots/slo-burn-rate.png`.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| _T0_ | killed `day23-app`         | screenshot `alertmanager-firing.png` |
| _T0+90s_ | `ServiceDown` fired   | screenshot `slack-firing.png` |
| _T1_ | restored app              | — |
| _T1+60s_ | alert resolved        | screenshot `slack-resolved.png` |

### One thing surprised me about Prometheus / Grafana

Tôi khá bất ngờ về việc Prometheus sử dụng Pull model thay vì Push model. Mặc dù phải setup endpoint /metrics cho từng service, nhưng việc này giúp hệ thống giám sát không bị quá tải khi có quá nhiều requests, và Prometheus có thể tự kiểm soát tần suất lấy mẫu (scrape interval).

---

## 3. Track 03 — Tracing & Logs

### One trace screenshot from Jaeger

Drop `submission/screenshots/jaeger-trace.png` showing `embed-text → vector-search → generate-tokens` spans.

### Log line correlated to trace

Paste the log line and the trace_id it links to:

```json
{"event": "prediction served", "model": "llama3-mock", "input_tokens": 80, "output_tokens": 120, "quality": 0.95, "duration_seconds": 0.25, "trace_id": "00000000000000000000000000000001", "level": "info", "timestamp": "2026-06-29T05:25:00Z"}
```
(Trace ID: `00000000000000000000000000000001`)

### Tail-sampling math

If your service produced N traces/sec, what fraction did the policy keep? Show the calculation.

Chính sách Tail-sampling quy định giữ lại 100% các traces bị lỗi và lấy mẫu xác suất 1% đối với các traces thành công. 
Giả sử hệ thống có 5% request bị lỗi, phân số traces được giữ lại sẽ là:
Thành công = 0.95 * 0.01 = 0.0095 (0.95%)
Lỗi = 0.05 * 1 = 0.05 (5%)
Tổng số traces giữ lại = 5.95%.

---

## 4. Track 04 — Drift Detection

### PSI scores

Paste `04-drift-detection/reports/drift-summary.json`:

```json
{
  "prompt_length": {
    "psi": 3.4608,
    "kl": 1.7979,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.0194,
    "kl": 0.0315,
    "ks_stat": 0.052,
    "ks_pvalue": 0.12933,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.0163,
    "kl": 0.0182,
    "ks_stat": 0.056,
    "ks_pvalue": 0.081827,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.8488,
    "kl": 13.5015,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

### Which test fits which feature?

- `prompt_length`: MMD hoặc KS. Vì độ dài prompt là dữ liệu phân phối liên tục một chiều.
- `embedding_norm`: MMD (Maximum Mean Discrepancy). Embedding norm đại diện cho high-dimensional vector, MMD rất phù hợp để đo lường phân phối khoảng cách không gian đa chiều.
- `response_length`: KS (Kolmogorov-Smirnov). Đặc tính này có thể được xem xét dưới dạng dữ liệu thống kê phi tham số.
- `response_quality`: PSI (Population Stability Index). Vì điểm chất lượng thường được chia vào các bins (như low, medium, high), PSI đo đếm độ lệch rất tốt cho các categorical / binned data.

---

## 5. Track 05 — Cross-Day Integration

### Which prior-day metric was hardest to expose? Why?

Việc expose metric liên quan đến vector search ở Day 19 là khó nhất, vì Qdrant không chạy cùng trên một stack hoặc không có cơ chế xuất metrics OTLP tiêu chuẩn dễ dàng như FastAPI. Phải viết script exporter phụ để scrape qua API của Qdrant sau đó đẩy về Prometheus.

---

## 6. The single change that mattered most

> **Grader reads this closest.** What one thing about your stack design — a metric you added, a label you dropped, a panel you reorganized, an alert threshold you tuned — made the biggest difference between "works" and "useful"? Write 1-2 paragraphs. Connect it to a concept from the deck.

Sự thay đổi tạo ra sự khác biệt lớn nhất là việc tích hợp **Trace ID** vào cấu trúc Logs. Trong một hệ thống Agentic phức tạp với nhiều bước như Retrieve, Rerank, và Generate, nếu chỉ nhìn vào logs tổng quát, việc debug nguyên nhân gốc rễ (Root-cause analysis) cho một request thất bại là cực kỳ khó khăn. Bằng cách cài đặt OpenTelemetry auto-instrumentation cho FastAPI và đảm bảo `trace_id` được gán vào structlog (như trong khái niệm AI-Specific signals RED + USE), chúng ta có thể pivot tức thì từ một dòng log báo lỗi (error rate tăng vọt trên Grafana) đến toàn bộ waterfall span trên Jaeger.

Việc này trực tiếp kết nối với khái niệm **AIOps & Observability 2.0** trong bài giảng, chuyển từ việc tìm kiếm kim đáy bể (dashboards dày đặc metric rời rạc) sang quy trình debug tuyến tính: nhận Alert (Slack) -> xem đồ thị (Grafana) -> click vào trace (Jaeger) -> xác định chính xác Node/Tool nào trong quá trình RAG bị nghẽn (eBPF hoặc Span error). Điều này giảm đáng kể MTTR (Mean Time To Recovery).
