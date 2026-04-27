# JobScope — Full-Stack Job Market Intelligence Platform

JobScope is a full-stack web application that analyzes job market data and provides AI-powered personalized job recommendations based on resume content. It combines React, Node.js/Express, Python (Flask + NLP/ML), MongoDB, and automated web scraping into a unified platform.

---

## User Review Required

> [!IMPORTANT]
> **Web Scraping Legality**: Scraping LinkedIn, Naukri, Indeed, etc. violates their ToS and their bots actively block scrapers. The plan includes placeholder scrapers with real-world workarounds (rotating headers, delays). For production, you should use official APIs (e.g., LinkedIn Jobs API, Indeed Publisher API) or pre-seeded mock data. The initial build will use **mock/seeded data** for jobs to keep the app fully functional.

> [!IMPORTANT]
> **Python Environment**: The ML/NLP microservices (Flask) require Python 3.9+, `pip`, and a virtual environment. The Node backend assumes Python is available at system level. Please confirm Python is installed.

> [!WARNING]
> **Email OTP**: Uses Gmail SMTP via Nodemailer. You must provide a Gmail account with an **App Password** (not your main password). 2FA must be enabled on the account. Fill in `EMAIL_USER` and `EMAIL_PASS` in the `.env` file before using this feature.

> [!NOTE]
> **Resume NLP**: Uses `pdf-parse` + `mammoth` (Node.js) for text extraction, then sends the text to the Flask ML service for skill/experience extraction using `spaCy` + a custom skill dictionary. This avoids heavy Python deps on the Node side.

---

## Open Questions

> [!IMPORTANT]
> 1. Should the initial build use **mock job data** (seeded into MongoDB) instead of live scrapers (which will be blocked)? — Recommended: YES, with scraper stubs you can swap later.
> 2. Do you want **file storage local** (uploads/ folder) or **cloud** (e.g., Cloudinary/S3)? — Plan uses local for simplicity.
> 3. Should the ML recommendations use **TF-IDF cosine similarity** (fast, no GPU) or **Sentence-BERT** (more accurate, heavier)? — Plan uses TF-IDF first with SBERT as an option.
> 4. Do you want the frontend served from the same Node server (static build) or as a **separate dev server** (Vite/CRA on port 3000)?  — Plan: Separate dev servers (React on 3000, Express on 5000, Flask on 8000).

---

## Proposed Changes

### 📁 Project Structure

```
job-project/
├── client/                    # React frontend (Vite)
│   ├── src/
│   │   ├── pages/             # Login, Signup, Dashboard, Upload, Jobs, Insights
│   │   ├── components/        # Navbar, JobCard, Charts, ResumeUploader
│   │   ├── context/           # AuthContext
│   │   ├── api/               # Axios API layer
│   │   └── App.jsx
│   └── index.html
├── server/                    # Node.js + Express backend
│   ├── controllers/           # auth, jobs, resume, recommendations
│   ├── models/                # User, Job, Recommendation (Mongoose)
│   ├── routes/                # /api/auth, /api/jobs, /api/resume, /api/recommend
│   ├── middleware/            # authMiddleware, errorHandler, upload (multer)
│   ├── utils/                 # emailService, jwtUtils, cronJobs
│   ├── uploads/               # Resume file storage
│   └── index.js
├── ml-service/                # Python Flask microservice
│   ├── app.py                 # Flask entry point
│   ├── nlp/
│   │   ├── extractor.py       # spaCy skill/experience extraction
│   │   └── skill_list.py      # Curated skill vocabulary
│   ├── recommender/
│   │   └── engine.py          # TF-IDF cosine similarity engine
│   ├── scraper/
│   │   └── job_scraper.py     # Selenium/requests scrapers (stub + mock)
│   └── requirements.txt
├── .env                       # Environment variables (not committed)
├── .env.example
└── README.md
```

---

### Component 1 — React Frontend (`client/`)

#### [NEW] `client/` — Vite + React App

**Pages:**

| Page | Route | Description |
|------|-------|-------------|
| Landing/Login | `/` | Hero section + login form |
| Signup | `/signup` | Registration + OTP verification modal |
| Dashboard | `/dashboard` | Charts: skill demand, salary, location |
| Upload Resume | `/upload` | Drag-and-drop resume upload + extracted skills display |
| Job Recommendations | `/jobs` | Job cards grid + "Recommend More Jobs" button |
| Market Insights | `/insights` | Detailed analytics charts |

**Key Components:**
- `<Navbar />` — responsive nav with auth state
- `<JobCard />` — card with title, company, skills chips, salary, match score
- `<ResumeUploader />` — drag-and-drop with progress, shows extracted skills
- `<SkillsChart />` — bar chart (Chart.js) for in-demand skills
- `<SalaryChart />` — histogram for salary distribution
- `<LocationMap />` — horizontal bar for location trends
- `<OTPModal />` — 6-digit OTP verification modal
- `<AuthContext />` — JWT token management via React Context

**Styling:** Vanilla CSS with CSS variables, dark mode, glassmorphism cards, gradient accents.

---

### Component 2 — Express Backend (`server/`)

#### [NEW] `server/index.js` — Entry Point
- Express app setup, CORS, middleware, routes

#### [NEW] `server/models/`
- **`User.js`** — `{ name, email, password (hashed), extractedSkills[], extractedExperience, resumeFilePath, otp, otpExpiry, isVerified }`
- **`Job.js`** — `{ title, company, skills[], location, experienceRequired, salary, source, url, postedAt }`
- **`Recommendation.js`** — `{ userId, jobId, score, createdAt }`

#### [NEW] `server/routes/` + `server/controllers/`

| Route | Method | Description |
|-------|--------|-------------|
| `/api/auth/signup` | POST | Create user, send OTP |
| `/api/auth/verify-otp` | POST | Verify OTP, issue JWT |
| `/api/auth/login` | POST | Send login OTP |
| `/api/auth/me` | GET | Get current user (JWT) |
| `/api/resume/upload` | POST | Upload + process resume via Flask |
| `/api/jobs` | GET | Get all scraped jobs |
| `/api/recommendations` | GET | Get user's recommended jobs |
| `/api/recommendations/refresh` | POST | Trigger fresh ML recommendations |
| `/api/insights` | GET | Aggregate stats for dashboard |

#### [NEW] `server/middleware/`
- **`auth.js`** — JWT verification middleware
- **`upload.js`** — Multer config (PDF/DOC/DOCX, 10MB limit)
- **`errorHandler.js`** — Centralized error responses

#### [NEW] `server/utils/`
- **`emailService.js`** — Nodemailer OTP + job alert emails
- **`cronJobs.js`** — `node-cron` daily scrape + recommendation + email trigger

---

### Component 3 — Flask ML Service (`ml-service/`)

#### [NEW] `ml-service/app.py` — Flask API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/extract` | POST | Extract skills + experience from resume text |
| `/recommend` | POST | Return ranked job matches for a user |
| `/scrape` | POST | Trigger job scraping (adds to MongoDB) |
| `/health` | GET | Health check |

#### [NEW] `ml-service/nlp/extractor.py`
- Uses `spaCy` (`en_core_web_sm`) + custom skill vocabulary
- Extracts: technical skills, soft skills, years of experience, job titles/roles
- Returns structured JSON

#### [NEW] `ml-service/recommender/engine.py`
- Loads all jobs from MongoDB
- Vectorizes job descriptions + user skills using `TF-IDF`
- Computes cosine similarity
- Returns top-N ranked jobs with scores

#### [NEW] `ml-service/scraper/job_scraper.py`
- Functions per source: `scrape_linkedin()`, `scrape_naukri()`, `scrape_indeed()`, `scrape_internshala()`, `scrape_unstop()`
- Uses `requests` + `BeautifulSoup` with realistic headers
- Falls back to mock data if blocked (for reliability)
- Inserts new jobs into MongoDB (deduplication by title+company)

#### [NEW] `ml-service/requirements.txt`
```
flask
flask-cors
pymongo
spacy
scikit-learn
requests
beautifulsoup4
python-dotenv
sentence-transformers  # optional, for SBERT upgrade
```

---

### Component 4 — Configuration Files

#### [NEW] `.env.example`
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/jobscope
JWT_SECRET=your_super_secret_jwt_key
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
FLASK_SERVICE_URL=http://localhost:8000
CLIENT_URL=http://localhost:3000
```

#### [NEW] `README.md`
Full setup instructions for all three services.

---

## Verification Plan

### Automated / Dev Verification
1. `npm run dev` (client) → React app loads on port 3000
2. `node index.js` (server) → Express listens on port 5000
3. `flask run` (ml-service) → Flask listens on port 8000
4. Test auth flow: signup → OTP → login → JWT stored
5. Test resume upload: upload PDF → extracted skills shown in UI
6. Test recommendations: job cards populate, "Recommend More Jobs" refreshes
7. Test dashboard: charts render with seeded data
8. Verify MongoDB collections: `users`, `jobs`, `recommendations`

### Manual Verification
- Confirm OTP email arrives (requires real `.env` email config)
- Confirm drag-and-drop resume upload works
- Confirm JWT persists across page refresh (localStorage)
- Confirm responsive design on mobile viewport
