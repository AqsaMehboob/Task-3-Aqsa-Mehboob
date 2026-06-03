# ◈ SmartRec — Smart AI Recommendation System

A professional, portfolio-ready AI recommendation web app built with **Python (Flask)**, **HTML/CSS**, and **Vanilla JavaScript**.

---

## 🎯 What It Does

SmartRec analyses your interests and ratings to generate personalised recommendations across 8 categories (Movies, Books, Tech, Music, Fashion, Travel, Food, Gaming) using a **hybrid weighted similarity scoring engine**.

---

## 🧠 How the AI Engine Works

Each of the 35+ catalogue items receives a **similarity score (0–100 %)** composed of four signals:

| Signal | Weight | Description |
|---|---|---|
| Category Match | 50 pts | Direct match with user-selected categories |
| Keyword Overlap | 30 pts | Jaccard-inspired similarity between item tags and user keywords |
| User Rating Bonus | 20 pts | Higher ratings on a category boost all items in that category |
| Popularity | 10 pts | Baseline popularity score normalised from item metadata |

Formula:
```
similarity % = min( (cat_pts + kw_pts + pop_pts + rating_pts) / 110 × 100, 100 )
```

Items are ranked descending by similarity score. A popularity tiebreaker is applied.

---

## 🗂️ Project Structure

```
smart_recommender/
│
├── app.py            ← Flask routes & API endpoints
├── recommender.py    ← Recommendation engine (all scoring logic)
├── data.py           ← 35+ item dataset + category metadata
├── requirements.txt  ← pip dependencies
│
├── templates/
│   └── index.html    ← Single-page dashboard UI
│
└── static/
    ├── style.css     ← Full design system, responsive layout
    └── script.js     ← Frontend state, API calls, rendering
```

---

## ⚡ Setup & Run

### 1. Create a virtual environment (recommended)
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
python app.py
```

### 4. Open in browser
```
http://127.0.0.1:5000
```

---

## 🔌 API Reference

### `POST /api/recommend`
Generate personalised recommendations.

**Request body:**
```json
{
  "categories": ["movies", "tech"],
  "keywords":   ["sci-fi", "python"],
  "ratings":    {"movies": 4, "tech": 5},
  "top_n":      12
}
```

**Response:**
```json
{
  "mode": "personalised",
  "recommendations": [
    {
      "id": "m3",
      "title": "Interstellar",
      "category": "movies",
      "similarity_score": 87.3,
      "breakdown": {
        "category_pts": 50,
        "keyword_pts": 18.5,
        "popularity_pts": 9.3,
        "rating_pts": 15.0,
        "similarity_pct": 87.3
      },
      ...
    }
  ]
}
```

### `POST /api/rate`
Store a category rating in the server session.
```json
{ "category": "movies", "rating": 4 }
```

### `GET /api/analytics`
Return rating profile and dataset statistics.

### `POST /api/reset`
Clear all session data.

### `GET /api/categories`
Return all category metadata.

---

## ✨ Features

- **Weighted similarity scoring** — 4-signal hybrid algorithm
- **Real-time personalisation** — ratings immediately influence scores
- **Dynamic ranking** — items re-ranked on every request
- **Score breakdown** — per-card signal contribution display
- **Analytics dashboard** — top-rated categories + dataset distribution
- **Session-based history** — ratings persist across requests
- **Input validation** — server-side error handling on all endpoints
- **Default recommendations** — popularity-based fallback when no input given
- **Keyboard shortcut** — Ctrl+Enter to generate
- **Responsive design** — works on mobile, tablet, desktop

---

## 🎨 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+, Flask 3 |
| Frontend | HTML5, CSS3, Vanilla JS (ES2020) |
| Fonts | DM Sans + DM Serif Display (Google Fonts) |
| Scoring | Custom Jaccard-inspired weighted algorithm |
| Storage | Flask server-side session (no database needed) |

---

## 📸 Screenshots

Run the app and visit `http://127.0.0.1:5000` to see:
1. **Hero section** — animated orbital UI
2. **Step 01** — category cards + keyword chips
3. **Step 02** — star rating interface per category
4. **Step 03** — ranked recommendation cards with score bars + breakdowns
5. **Analytics** — rating profile chart + dataset breakdown

---

*Built as a portfolio project demonstrating AI recommendation system concepts.*
