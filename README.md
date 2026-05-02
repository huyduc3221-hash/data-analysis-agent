# data-analysis-agent
# 🤖 Agentic Data Analysis System

> Hệ thống phân tích dữ liệu đa tác nhân — cho phép doanh nghiệp đặt câu hỏi bằng ngôn ngữ tự nhiên và nhận báo cáo chuyên sâu trong vài phút, không cần biết lập trình.

---

## 📌 Vấn đề giải quyết

Các doanh nghiệp SME thường thiếu đội ngũ data analyst chuyên sâu nhưng vẫn cần ra quyết định kinh doanh dựa trên dữ liệu từ nhiều nguồn (CRM, bán hàng, kho vận). Quy trình thủ công hiện tại:

- ⏳ Mất **3–5 ngày** để tổng hợp và phân tích một báo cáo
- 💸 Chi phí nhân sự cao, kết quả không nhất quán
- 🚧 Người ra quyết định phụ thuộc hoàn toàn vào bộ phận kỹ thuật

**Giải pháp:** Hệ thống multi-agent tự động hóa toàn bộ pipeline từ câu hỏi → dữ liệu → insight → báo cáo.

---

## 🏗️ Kiến trúc hệ thống

```
User (Natural Language)
        │
        ▼
┌─────────────────────┐
│  Orchestrator Agent │  ← Phân tích ý định, lập kế hoạch đa bước
└─────────┬───────────┘
          │
    ┌─────┴──────┐
    ▼            ▼
┌──────────┐  ┌──────────────┐
│  Data    │  │   Insight    │
│  Agent   │  │   Agent      │
│          │  │              │
│ • SQL gen│  │ • Chain-of-  │
│ • Self-  │  │   thought    │
│   correct│  │   reasoning  │
│ • Retry  │  │ • Root cause │
│   loop   │  │   analysis   │
└────┬─────┘  └──────┬───────┘
     └────────┬───────┘
              ▼
     ┌─────────────────┐
     │  Report Agent   │  ← Tổng hợp báo cáo + biểu đồ
     └─────────────────┘
              │
              ▼
     📊 Báo cáo cuối cùng
```

---

## 🔄 Luồng xử lý chi tiết

### 1. Orchestrator Agent
- Tiếp nhận yêu cầu ngôn ngữ tự nhiên từ người dùng
- Phân tích ý định và lập kế hoạch thực thi nhiều bước
- Xác định nguồn dữ liệu cần truy cập
- Điều phối các agent con hoạt động song song

### 2. Data Agent
- Tự động sinh truy vấn SQL phù hợp với schema của từng khách hàng
- **Self-correction loop:** Nếu truy vấn thất bại hoặc kết quả bất thường, agent tự suy luận nguyên nhân và thử lại
- Không cần can thiệp thủ công của người dùng

### 3. Insight Agent *(Chain-of-Thought Reasoning)*
- Nhận kết quả thô từ Data Agent
- Thực hiện suy luận chuỗi dài để tìm nguyên nhân gốc rễ
- So sánh xu hướng theo thời gian
- Đưa ra đề xuất hành động cụ thể theo ngữ cảnh ngành

### 4. Report Agent
- Tổng hợp kết quả thành báo cáo có biểu đồ
- Ngôn ngữ phù hợp với người không có nền tảng kỹ thuật
- Xuất file PDF / dashboard trực tiếp

---

## 📊 Kết quả đạt được

| Chỉ số | Trước | Sau |
|--------|-------|-----|
| Thời gian ra báo cáo | 3–5 ngày | < 5 phút |
| Chi phí nhân sự/báo cáo | Cao | Giảm ~80% |
| Số yêu cầu xử lý/ngày | 10–20 (thủ công) | 200+ (tự động) |
| Độ chính xác so với analyst | — | ~87% |

- 🏢 **12 doanh nghiệp SME** đang sử dụng
- 📈 **~200 yêu cầu phân tích/ngày**
- 🔢 **3–4 triệu token/ngày** tiêu thụ qua Claude API

---

## 🛠️ Tech Stack

- **AI Core:** Claude API (Anthropic) — Orchestration, reasoning, SQL generation
- **Backend:** Python, FastAPI
- **Database:** PostgreSQL, MySQL (multi-tenant schema)
- **Visualization:** Plotly, Pandas
- **Infrastructure:** Docker, AWS EC2

---

## 🚀 Cài đặt & Chạy thử

```bash
# Clone repo
git clone https://github.com/your-username/data-analysis-agent.git
cd data-analysis-agent

# Cài đặt dependencies
pip install -r requirements.txt

# Cấu hình API key
cp .env.example .env
# Điền ANTHROPIC_API_KEY vào file .env

# Chạy server
uvicorn main:app --reload
```

---

## 📁 Cấu trúc thư mục

```
data-analysis-agent/
├── agents/
│   ├── orchestrator.py     # Orchestrator Agent
│   ├── data_agent.py       # Data Agent + self-correction
│   ├── insight_agent.py    # Chain-of-thought reasoning
│   └── report_agent.py     # Report generation
├── core/
│   ├── claude_client.py    # Claude API wrapper
│   ├── sql_generator.py    # Dynamic SQL generation
│   └── schema_loader.py    # Multi-tenant schema management
├── api/
│   └── routes.py           # FastAPI endpoints
├── requirements.txt
├── .env.example
└── README.md
```

---

## 📄 License

MIT License — xem file [LICENSE](LICENSE) để biết thêm chi tiết.

---

> Built with ❤️ using [Claude API](https://www.anthropic.com) by Anthropic
