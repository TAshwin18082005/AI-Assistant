# 🔐 AI Code Review Assistant

> A lightweight, local-first code review tool that catches bugs and security issues before you commit. Your private, always-available code reviewer.

**Author:** Ashwin Thakur

## 📌 What is it?

A production-ready microservices application that analyzes Python code for:
- 🔒 **Security vulnerabilities** (hardcoded secrets, eval/exec misuse, SQL injection risks)
- 🐛 **Logic errors** (division by zero, infinite loops, undefined variables)
- 📊 **Code quality issues** (lint errors, style violations, complexity issues)

Unlike copy-pasting code into ChatGPT, this runs **100% locally** on your machine with zero cloud uploads. Think of it as a second pair of eyes that never sleeps.

## ✨ Features

| Feature | Description |
|---------|-------------|
| **🛡️ Security Analysis** | Uses Bandit to detect hardcoded secrets, unsafe eval/exec, SQL injection patterns |
| **📈 Risk Scoring** | Intelligent 0-100 risk score combining severity levels of all findings |
| **🎯 Quality Metrics** | Linting via Flake8, code complexity analysis, and quality score calculation |
| **🧠 Deep Logic Analysis** | AST parsing to catch runtime errors (undefined variables, division by zero) |
| **⚡ Async Queue Processing** | Redis-powered background processing—submit code and get async results |
| **🎨 Modern Dark UI** | Responsive, glassmorphism web interface with real-time feedback |
| **🐳 Docker-Ready** | Full microservices stack with Docker Compose for one-command deployment |

## 🏗️ Architecture

```
┌─────────────────┐
│   Web Browser   │
│  (Vanilla JS)   │
└────────┬────────┘
         │ HTTP
┌────────▼────────────────────────┐
│   FastAPI Service               │
│  - POST /review - Submit code   │
│  - GET /status - Poll results   │
│  - GET / - Serve UI             │
└────────┬────────────────────────┘
         │ Queue (Redis)
┌────────▼────────────────────────┐
│   Worker Service (Async)        │
│  - Flake8 (Linting)             │
│  - Bandit (Security)            │
│  - AST Analysis (Logic)         │
│  - Risk/Quality Scoring         │
└────────┬────────────────────────┘
         │ Results (Redis)
         └─────────────────────────┘
```

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Backend API** | FastAPI (Python 3.9+) + uvicorn |
| **Background Worker** | Python with Redis-py |
| **Analysis Tools** | Flake8, Bandit, AST parser |
| **Message Queue** | Redis |
| **Frontend** | Vanilla HTML5/CSS3/JavaScript |
| **Containerization** | Docker & Docker Compose |
| **Testing** | pytest with mocking |

## 📦 Installation & Setup

### Option 1: Docker Compose (Recommended - Production)

**Fastest way to get everything running:**

```bash
# Clone and navigate
git clone <repo>
cd AI_code_assist

# One command to rule them all
docker-compose up

# Open browser
open http://localhost:8000
```

**What happens:**
- 🐳 Spins up Redis container for job queue
- 🔧 API service listens on port 8000
- ⚙️ Worker service processes jobs in background

### Option 2: Local Development Setup

**For development without Docker:**

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Start Redis (using Docker or local installation)
redis-server

# 3. Terminal 1: Start worker
python worker/processor.py

# 4. Terminal 2: Start API
uvicorn api.main:app --reload --port 8000

# 5. Open http://localhost:8000 in browser
```

### Option 3: Serverless/Vercel Deployment

```bash
# Deploy with Vercel for free serverless hosting
vercel

# Uses synchronous mode (no Redis) for quick demos
# Check vercel.json for configuration
```

## 🚀 Usage Examples

### Example 1: Vulnerable Code Detection

**Submit this code:**
```python
import requests
import pickle

API_KEY = "sk-proj-abcd1234xyz"  # ⚠️ Hardcoded secret

def unsafe_deserialize(data):
    return pickle.loads(data)  # ⚠️ Unsafe deserialization

def sql_query(user_input):
    query = f"SELECT * FROM users WHERE id = {user_input}"  # ⚠️ SQL injection
    return requests.get(f"db.example.com?q={query}")
```

**Risk Assessment:**
```json
{
  "submission_id": "abc-123-def",
  "risk_score": 85,
  "quality_score": 45,
  "status": "completed",
  "findings": {
    "critical": [
      "Hardcoded secret detected: API key found in code",
      "Potential SQL injection vulnerability",
      "Unsafe deserialization with pickle"
    ],
    "warnings": [
      "Unused import: requests",
      "Missing docstring",
      "Function too complex"
    ]
  }
}
```

### Example 2: Logic Error Detection

**Submit this code:**
```python
def calculate_average(numbers):
    total = sum(numbers)
    average = total / len(numbers)  # Can fail if empty
    return average

def infinite_loop():
    x = 0
    while x >= 0:
        x += 1  # Never stops!
```

**Findings:**
- ⚠️ Potential ZeroDivisionError if `numbers` is empty
- ⚠️ Infinite loop detected in `infinite_loop()`

## 📊 API Documentation

### POST `/review`
Submit code for analysis

**Request:**
```json
{
  "code": "import os\nprint(os.system('ls'))",
  "language": "python"
}
```

**Response:**
```json
{
  "submission_id": "uuid-here",
  "status": "queued"
}
```

### GET `/status/{submission_id}`
Get analysis results

**Response:**
```json
{
  "submission_id": "uuid-here",
  "status": "completed",
  "risk_score": 72,
  "quality_score": 58,
  "analysis": {...}
}
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov

# Run specific test file
pytest tests/test_api.py -v

# Test worker
pytest tests/test_worker.py -v
```

**Sample test output:**
```
tests/test_api.py::test_review_endpoint PASSED
tests/test_worker.py::test_bandit_detection PASSED
tests/test_worker.py::test_ast_parsing PASSED
========================= 15 passed in 2.34s =========================
```

## 📁 Project Structure

```
AI_code_assist/
├── api/
│   ├── main.py              # FastAPI app
│   ├── models.py            # Pydantic models
│   ├── index.py             # Vercel serverless
│   └── static/              # Frontend files
│       ├── index.html
│       ├── app.js
│       └── style.css
├── worker/
│   ├── processor.py         # Job consumer
│   └── analyzer.py          # Analysis engine
├── shared/
│   ├── config.py            # Config management
│   └── redis_client.py      # Redis helpers
├── tests/
│   ├── test_api.py
│   └── test_worker.py
├── docker-compose.yml       # Full stack setup
├── Dockerfile
├── requirements.txt
└── README.md
```

## 🔍 How It Works

1. **You submit code** via web interface or API
2. **API validates** and queues the submission to Redis
3. **Server returns immediately** with submission_id for polling
4. **Worker picks up** the job from queue
5. **Analyzer runs:**
   - Flake8 for linting
   - Bandit for security
   - AST parser for logic errors
6. **Results stored** back in Redis
7. **Frontend polls** `/status` and displays results in real-time

## ⚙️ Configuration

**Environment Variables:**
```bash
REDIS_HOST=localhost          # Redis server address
REDIS_PORT=6379              # Redis port
REDIS_DB=0                    # Database number
API_PORT=8000                 # FastAPI port
WORKER_TIMEOUT=30             # Analysis timeout (seconds)
```

**Set in `.env` or `docker-compose.yml`**

## 🐛 Known Issues & Limitations

- Currently supports **Python** analysis; other languages planned
- Large files (>1MB) may timeout—optimize your code first!
- Requires modern browser (Chrome, Firefox, Safari, Edge)

## 📝 Future Enhancements

- [ ] JavaScript/TypeScript analysis
- [ ] C/C++ support via static analyzers
- [ ] Real-time collaborative code review
- [ ] Integration with GitHub/GitLab webhooks
- [ ] Custom rule engine for organization standards

## 📚 Learning Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com)
- [Bandit Security Tool](https://bandit.readthedocs.io)
- [Flake8 Style Guide](https://flake8.pycqa.org)
- [Redis Documentation](https://redis.io/documentation)

## 🤝 Contributing

Found a bug? Have a feature idea? Contributions welcome!

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Ashwin Thakur** - Full-stack developer passionate about code quality and security.

---

**Made with ❤️ for developers who care about code**

### Option 2: Serverless / Vercel (Fastest for Demos)
This runs in "Synchronous Mode" (No Redis, No Worker). Ideal for hosting a quick demo on Vercel's free tier.
- **API**: Handles analysis directly in the request.
- **Deploy**: Connect your GitHub repo to Vercel and it just works (config is in `vercel.json`).

### Option 3: Local Dev (Manual)
If you want to hack on the code:

1.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
2.  **Start Redis**: (You'll need a local redis-server running on default port 6379, or use docker for just redis).
3.  **Start the Worker**:
    ```bash
    python worker/processor.py
    ```
4.  **Start the API** (in a new tab):
    ```bash
    uvicorn api.main:app --reload
    ```

## Usage
1.  Open the web UI.
2.  Paste a chunk of Python code (e.g., `def foo(): eval(input())`).
3.  Hit **Analyze**.
4.  Watch the score drop and the security flags pop up.

## Testing
We take reliability seriously. Run the full suite (Unit + Integration) with:
```bash
pytest
```
Currently passing 100% of tests.

## Roadmap
- [ ] Add support for JavaScript/TypeScript analysis.
- [ ] Authentication layer for multi-user teams.
- [ ] GitHub App integration for PR comments.

---
*Built with coffee and Python.*
