# AI-Powered College Recommendation & Smart CAP Option Form Generator

> **Final-Year BE Artificial Intelligence & Data Science Engineering Capstone Project**  
> *Designed for Maharashtra MHT-CET Engineering Admissions.*

---

## 📌 1. Project Overview

**CET CollegeAI** is an intelligent web platform designed to assist Maharashtra engineering aspirants (MHT-CET candidates) in finding optimal colleges and branches. Based on historical DTE Maharashtra cutoff percentile trends across CAP Rounds 1–4, student category, gender, home university, budget, and location preferences, the system provides:

1. **AI Estimated Admission Probability Engine**: Calculates real-time percentage odds for each college-branch pair and classifies recommendations into **DREAM**, **TARGET**, and **SAFE** categories.
2. **Smart CAP Option Form Generator**: Auto-generates prioritized Round 1–4 option forms that can be reordered via drag-and-drop or priority arrow buttons, saved, and exported to PDF or printed.
3. **Multi-College Comparison Matrix**: Enables side-by-side comparison of 2 to 4 colleges across 10+ metrics including fees, cutoffs, campus placement packages, and hostel facilities.
4. **Historical Cutoff & Placement Analytics**: Interactive data visualizations powered by Recharts for 3-year historical cutoffs (2024–2026) and sector-wise recruitment statistics.
5. **AI Admission Counsellor Chatbot**: Conversational AI assistant offering instant guidance on CAP round strategy, branch choices (CSE vs AI/DS vs IT), and cutoff queries.
6. **Administrator Management Portal**: Dedicated admin panel for uploading cutoff `.csv` datasets, managing college registries, and tracking student statistics.

---

## 🚀 2. Features

- **Public Landing Page**: Modern EdTech design featuring a hero section, dynamic dashboard preview, 7 feature highlights, and a 6-step timeline.
- **Student Profile Form**: Input form supporting CET Percentile (0–100 score validation), Category (OPEN, OBC, SC, ST, EWS), Gender, Home University (SPPU, MU, etc.), multi-select branch priorities, location preference, annual budget, and priority weightage sliders.
- **Round-Wise Recommendations**: Interactive tabs for **CAP Round 1, Round 2, Round 3, and Round 4** passing `GET /api/recommendations?round=X`.
- **Smart CAP Form Generator**: Ranked option list with Up/Down priority reordering, option deletion, custom college addition, and instant **jsPDF export**.
- **Global College Search**: Modal search bar (`⌘K`) searching colleges by DTE Code (e.g. `6006`, `3012`), College Name, Branch, or City.
- **Notification Center**: Real-time notification dropdown with unread badges and mark-as-read controls.
- **Admin CSV Upload Dropzone**: Supports drag & drop `.csv` cutoff file upload with progress bar indicators and status feedback.

---

## 🛠️ 3. Technology Stack

- **Core**: React.js (v18 / v19), Vite build system, JavaScript (ES6+), HTML5, CSS3.
- **Styling & Icons**: Tailwind CSS v3 with custom glassmorphic utilities and AI indigo/purple color palette, Lucide React icons.
- **Data Visualization**: Recharts for interactive line and bar charts.
- **API & Networking**: Axios service layer with environment variable configuration (`VITE_API_URL`).
- **Export Utilities**: `jspdf` for option form PDF downloads, `canvas-confetti` for celebratory micro-animations.

---

## 📁 4. Project Folder Structure

```
c:/Users/ADMIN/OneDrive/Desktop/Cutoff/New folder/
├── .env                       # Environment configuration (VITE_API_URL)
├── index.html                 # Main HTML entry point
├── package.json               # Dependencies & npm scripts
├── postcss.config.js          # PostCSS configuration
├── tailwind.config.js         # Tailwind CSS design system configuration
├── vite.config.js             # Vite configuration
└── src/
    ├── assets/                # Images & static assets
    ├── components/
    │   ├── cards/             # RecommendationCard, KpiStatCard, OptionCard
    │   ├── charts/            # CutoffTrendChart, PlacementChart
    │   ├── common/            # Header, Footer, Sidebar, Topbar, NotificationDropdown, GlobalSearchModal
    │   └── filters/           # CollegeFilterPanel
    ├── context/
    │   ├── AuthContext.jsx font-bold # User & Admin Auth State
    │   ├── StudentProfileContext.jsx # Rahul Patil mock profile state
    │   └── NotificationContext.jsx  # Notification alert queue
    ├── data/
    │   └── mockColleges.js    # Comprehensive MHT-CET Colleges database & 2024–2026 cutoffs
    ├── layouts/
    │   ├── StudentLayout.jsx  # Collapsible sidebar + topbar wrapper
    │   └── AdminLayout.jsx    # Admin portal wrapper
    ├── pages/
    │   ├── LandingPage.jsx          # Public Hero & Features
    │   ├── LoginPage.jsx            # Student & Admin Login with demo shortcuts
    │   ├── RegisterPage.jsx         # Student registration with live validations
    │   ├── ProfilePage.jsx          # CET Score & preference input form
    │   ├── DashboardPage.jsx        # Main Student Dashboard & Stats
    │   ├── RecommendationsPage.jsx  # Round 1–4 AI College Recommendations
    │   ├── CapFormGeneratorPage.jsx # Smart CAP Option Form Generator & PDF Export
    │   ├── CollegeDetailPage.jsx    # College Overview & Cutoff Charts
    │   ├── CollegeComparePage.jsx   # 2–4 College Matrix Comparison
    │   ├── CutoffAnalyticsPage.jsx  # Historical Cutoff Data Visualization
    │   ├── PlacementAnalyticsPage.jsx # Placement Metrics & Company Breakdown
    │   ├── AiCounsellorPage.jsx     # Conversational AI Admissions Chatbot
    │   ├── SettingsPage.jsx         # Profile Settings & Preferences
    │   └── AdminDashboardPage.jsx   # Admin CSV upload & College Management
    ├── services/
    │   └── api.js                  # Axios REST API Service Layer with mock fallback engine
    ├── App.jsx                      # React Router configuration
    ├── index.css                    # Tailwind CSS directives & glassmorphism styles
    └── main.jsx                     # React DOM entry point
```

---

## 💻 5. Installation & Setup Instructions

### Prerequisites
- Node.js (v18.0.0 or higher)
- npm (v9.0.0 or higher)

### Installation Steps

1. **Clone or Navigate to Project Directory**:
   ```bash
   cd "c:\Users\ADMIN\OneDrive\Desktop\Cutoff\New folder"
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create or verify `.env` file in the project root:
   ```env
   VITE_API_URL=http://localhost:5000/api
   VITE_APP_NAME=CET CollegeAI
   ```

4. **Start Development Server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

5. **Build for Production**:
   ```bash
   npm run build
   ```

---

## 🔗 6. Backend REST API Requirements (For Integration)

The frontend service layer (`src/services/api.js`) is completely decoupled from UI components using Axios. To connect your Python (Flask/FastAPI/Django) or Node.js ML backend later, implement the following REST endpoints:

| Method | Endpoint | Description | Query / Payload |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Student Registration | `{ fullName, email, mobile, password }` |
| `POST` | `/api/auth/login` | Student / Admin Login | `{ email, password }` |
| `GET` | `/api/student/profile` | Fetch Student Profile | Bearer Token |
| `PUT` | `/api/student/profile` | Update Profile & Scores | Profile JSON |
| `GET` | `/api/recommendations` | Get Round-wise Recommendations | `?round=1&percentile=95.42&category=OPEN` |
| `GET` | `/api/colleges/:id` | Get College Details & Cutoffs | College ID |
| `POST` | `/api/cap/generate` | Generate Ranked CAP Options | `{ round: 1, profile: {...} }` |
| `POST` | `/api/cap/save` | Save CAP Option List | `{ options: [...] }` |
| `POST` | `/api/colleges/compare` | Compare Colleges | `{ ids: ['coep-pune', 'vjti-mumbai'] }` |
| `GET` | `/api/analytics/placement` | Placement Statistics | N/A |
| `POST` | `/api/chat` | AI Admissions Chatbot | `{ message: "...", context: {...} }` |
| `POST` | `/api/admin/cutoffs/upload` | Upload Cutoff CSV File | `multipart/form-data` |

---

## 👤 7. Demo Accounts Preloaded

For presentation and demonstration:

- **Demo Student Login**:
  - Name: **Rahul Patil**
  - Email: `rahul.patil@gmail.com`
  - CET Percentile: **95.42 %ile**
  - Category: **OPEN**
  - Preferred Location: **Pune**
  - Home University: **Savitribai Phule Pune University**

- **Demo Admin Login**:
  - Email: `admin@cetcollegeai.ac.in`
  - Password: `admin123`

---

## 🔮 8. Future Improvements

- **ML Model Integration**: Connect backend Random Forest / XGBoost regression models for precise percentile vs cutoff prediction.
- **Seat Matrix Integration**: Real-time intake seat matrix updates during DTE CAP rounds.
- **WhatsApp Alerts**: Instant SMS/WhatsApp alerts for CAP allotment notifications.
