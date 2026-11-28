# 🎓 StudySphere: Person 3 Viva & Presentation Master Guide (Hinglish)

> **Role Title:** AI Study Studio, Document Parsing, Auto-Grading & Gamified Points Ledger  
> **Tech Stack:** Python 3.13, Django 5.2, Django Channels / Daphne, OpenAI API / Local Regex NLP, pypdf, python-docx, python-pptx, WhiteNoise, Docker.

---

## 📌 Index / Table of Contents
1. [30-Second Elevator Pitch (Examiner ke samne opening statement)](#1-30-second-elevator-pitch)
2. [High-Level Architecture (Aapne kya banaya aur kyu banaya)](#2-high-level-architecture)
3. [Deep Dive: All 8 Core Modules & Features](#3-deep-dive-into-all-features)
   - Module 1: Multi-Format Document Ingestion Engine (`pypdf`, `docx`, `pptx`)
   - Module 2: Dual-Engine AI Pipeline (Cloud LLM + Offline Fallback)
   - Module 3: AI Quotas & Usage Tracking (`AIUsage`)
   - Module 4: The 4 Study Modes (Summary, Questions, ELI5, Practice Quiz)
   - Module 5: Interactive Quiz Generator & Auto-Grading Engine
   - Module 6: Financial-Grade Gamified Points Ledger (`PointsTransaction`)
   - Module 7: Event-Driven Automation via Django Signals (`hub/signals.py`)
   - Module 8: Live Leaderboard, Badges & Daily Streak Engine
4. [Exact File & Code Ownership (Map of your code)](#4-exact-file--code-ownership)
5. [Top 15 Tricky Viva Questions with Ready-to-Speak Answers](#5-top-15-tricky-viva-questions--answers)
6. [Step-by-Step Live Demo Script (Presentation me kya dikhana hai)](#6-live-demo-script-presentation-flow)

---

## 1. 30-Second Elevator Pitch

Examiner jab poochhe: *"What was your role in this project?"* — Tab confident hokar yeh bolna hai:

### 🇬🇧 English Pitch:
> *"In StudySphere, I owned the **AI Study Studio**, the **Multi-format Document Processing Pipeline**, and the **Gamified Points Ledger**. Specifically, I built text extraction engines for PDF, DOCX, and PPTX files in-memory. I architected our Dual-Engine AI pipeline that queries OpenAI's GPT models when available, but seamlessly falls back to a deterministic, zero-latency local NLP regex engine if offline. I also developed the interactive auto-graded quiz system, and designed a financial-grade, immutable double-entry Points Ledger backed by Django Signals that drives our live Leaderboard, badges, and user streaks."*

### 🇮🇳 Hinglish Explanation (Aapke samajhne ke liye):
> *"Sir/Ma'am, maine StudySphere ka backend intelligence aur reward system design kiya hai:  
> 1. Jab student koi PDF, Word doc, ya PowerPoint slide upload karta hai, mera engine usme se text extract karke study-ready format me lata hai.  
> 2. Maine ek Dual AI Engine banaya hai — agar internet ya OpenAI API key available hai toh GPT model use hota hai, aur agar server offline hai ya API fail hoti hai toh mera likha hua local regex NLP engine 0-downtime par kaam karta hai.  
> 3. Maine interactive auto-grading quiz system banaya jo JSON schema se quiz generate aur grade karta hai.  
> 4. Sabse important, maine simple `user.points += 10` karne ke bajaye ek **Financial-Grade Immutable Ledger** banaya hai jo har point transaction ko audit-trail ke saath record karta hai, aur Django Signals ke through automatic events par reward deta hai."*

---

## 2. High-Level Architecture

Mera kaam platform ke 3 core pillars par centered hai:

```
[Uploaded Document (PDF / DOCX / PPTX / MD)]
                   │
                   ▼ (BytesIO in-memory stream)
     [Text Extraction Engine] (Max 50,000 chars)
                   │
                   ▼
       [Dual-Engine AI Pipeline]
        /                     \
       ▼                       ▼
 [OpenAI GPT-4.1-mini]    [Local Regex NLP Engine]
 (Cloud Mode)             (100% Offline / Privacy Fallback)
        \                     /
         ▼                   ▼
    4 Study Modes: Summary | Questions | ELI5 | Interactive Quiz
                                                      │
                                                      ▼ (Session Staging)
                                             [Auto-Grading Engine]
                                                      │
                                                      ▼ (QuizAttempt Created)
                                             [Django Signals System]
                                                      │
                                                      ▼
                                       [PointsTransaction Ledger]
                                  (Idempotent, Atomic, Double-Entry)
                                                      │
                                                      ▼
                                         [Live Leaderboard & Streaks]
```

---

## 3. Deep Dive into All Features

### 🟢 Module 1: Multi-Format Document Ingestion Engine
- **Files:** `hub/services.py` (`extract_text_from_upload`, `_extract_docx`, `_extract_pptx`), `hub/views.py` (`material_create`, `material_edit`)
- **Libraries Used:** `pypdf`, `python-docx`, `python-pptx`, `io.BytesIO`

#### Working:
1. **In-Memory Processing:** File disk par temp write nahi hoti. `uploaded_file.read()` ko `BytesIO` me wrap karke memory me directly stream kiya jata hai. Isse disk I/O bottlenecks avoid hote hain.
2. **File Formats Handled:**
   - `.txt` / `.md`: Direct UTF-8 decode with `errors="replace"`.
   - `.pdf`: `pypdf.PdfReader` use karke sabhi pages ka text extract karke `\n` se join kiya jata hai.
   - `.docx`: Paragraphs aur docx tables ke cells ka text extract karta hai.
   - `.pptx`: Slides ke andar ke text frames aur tables ka text extract karta hai.
3. **Safety Limit (50,000 Characters):** Ek strict slice `[:50_000]` lagaya gaya hai. Isse LLM token limits exceed nahi hoti aur server memory spike nahi karta.
4. **`seek(0)` Call:** View me text extract karne ke baad `material.file.seek(0)` call hota hai taaki Django file storage me file corrupt ya empty save na ho.

---

### 🟢 Module 2: Dual-Engine AI Pipeline (Cloud + Offline Fallback)
- **Files:** `hub/services.py` (`learning_assist`, `local_learning_assist`)

#### Architecture:
1. **Cloud Mode (OpenAI):**
   - Agar environment me `OPENAI_API_KEY` configured hai, toh OpenAI client initialize hota hai.
   - Model: `gpt-4.1-mini` (configurable in settings).
   - Structured system prompts diye gaye hain taaki hallucinations na ho aur strict responses milein.
2. **Deterministic Local Fallback Mode (Zero External Dependency):**
   - Agar API key missing hai, network down hai, rate limit exceed ho gayi ya koi exception aayi, toh code crash hone ke bajaye instantly `local_learning_assist(text, action)` call karta hai.
   - Yeh engine custom regex `r"(?<=[.!?])\s+"` se sentence segmentation karta hai.
   - 12 characters se chhote fragmented sentences ko filter out karta hai.
   - Zero-latency (under 5 milliseconds), zero API cost, 100% private and offline reliable.

---

### 🟢 Module 3: AI Quotas & Usage Tracking
- **Files:** `hub/models.py` (`AIUsage`), `hub/views.py` (`ai_studio`)

#### Working:
- Model `AIUsage` har request ka:
  - `user`: Kaunsa student request kar raha hai.
  - `action`: summary, questions, explain, ya quiz.
  - `provider`: `"openai"`, `"local"`, ya `"local-fallback"`.
  - `input_characters` & `output_characters`: Observability and audit ke liye.
- **Quota Check:** `ai_studio` view me `AIUsage.objects.filter(user=request.user, created_at__date=today).count()` check hota hai.
- Agar count `>= settings.AI_DAILY_REQUEST_LIMIT` (default: 20 per day), toh user ko friendly message milta hai: *"You have reached today's AI Study Studio limit. Try again tomorrow."* Isse API bill explosion aur spam dono rukte hain.

---

### 🟢 Module 4: The 4 Study Modes
1. **Summary Mode (`summary`):** Pura chapter ya uploaded notes ko concise bulleted summary me convert karta hai. Local fallback first 3 salient sentences nikalta hai.
2. **Revision Questions (`questions`):** Self-assessment ke liye key short-answer questions generate karta hai.
3. **ELI5 / Concept Simplifier (`explain`):** Complex academic topics ko simple real-world analogy ke saath explain karta hai.
4. **Auto-Graded Practice Quiz (`quiz`):** 5 Multiple Choice Questions with options (A, B, C, D) aur correct answer explanations generate karta hai.

---

### 🟢 Module 5: Interactive Quiz Generator & Auto-Grading Engine
- **Files:** `hub/services.py` (`_generate_local_quiz`, `parse_quiz_result`, `grade_quiz`), `hub/views.py` (`grade_quiz_view`), `templates/hub/quiz_results.html`

#### Technical Pipeline:
1. **Strict JSON Schema Contract:**
   OpenAI prompt and local generator dono strict JSON format output karte hain:
   ```json
   [
     {
       "question": "What is ...?",
       "choices": ["A) ...", "B) ...", "C) ...", "D) ..."],
       "answer": "A",
       "explanation": "Because ..."
     }
   ]
   ```
2. **Session Staging:**
   Jab quiz generate hota hai, toh raw JSON string ko `request.session["pending_quiz"]` me store kiya jata hai. Isse client-side HTML inspect karke koi correct answer cheat nahi kar sakta!
3. **Auto-Grading (`grade_quiz_view`):**
   - User jab form submit karta hai, view session se quiz nikal kar pop kar deta hai (single-use token mechanism).
   - `grade_quiz()` function user ke selected option ko correct answer se match karta hai (`is_correct = user_answer == correct_answer`).
   - Percentage calculate hoti hai: `score_percent = round((correct / total) * 100)`.
   - `QuizAttempt` table me entry create hoti hai.
   - Result screen (`quiz_results.html`) par green/red indicator, wrong answer ke against correct answer, aur detailed explanation render hoti hai.

---

### 🟢 Module 6: Financial-Grade Gamified Points Ledger
- **Files:** `hub/models.py` (`PointsTransaction`), `hub/services.py` (`award_points`, `revoke_points_transaction`, `accept_doubt_solution`)

#### Why Normal Points Systems Fail:
Normal projects me log `user.profile.points += 10; user.profile.save()` likh dete hain. Yeh 3 major reasons se production-ready nahi hota:
1. **Race Conditions:** Agar user ne 2 tabs me sath click kiya toh points override ho jate hain.
2. **No Audit Trail:** Agar points 150 hain, toh pata nahi chalta ki kis note ya kis doubt ke liye points mile the.
3. **Reversal Problem:** Agar kisi ne abusive note upload kiya jiske points mil chuke the aur moderator ne use delete kiya, toh points kaise minus honge?

#### Hamara Solution: Double-Entry Immutable Ledger (`PointsTransaction`)
- Har transaction ka ek unique **`transaction_key`** hota hai (e.g. `NOTE_SHARED:StudyMaterial:42`).
- `PointsTransaction` table me `points` field **positive ya negative integer** ho sakti hai.
- **Idempotency:** `transaction.atomic()` aur `PointsTransaction.objects.get_or_create()` use hota hai. Agar koi API ya request 10 baar bhi trigger ho, reward sirf **ek hi baar** milega!
- **Zero Record Deletion (Immutable):** Agar koi reward revoke hota hai, purana record delete nahi hota! Uska status `REVOKED` mark hota hai aur ek opposite negative transaction generate hoti hai (`REWARD_REVOKED:PointsTransaction:42` with `-25 pts`).
- **Points Breakdown:**
  - Share Study Notes (`NOTE_SHARED`): **`+25 pts`**
  - Solve Academic Doubt (`DOUBT_SOLVED`): **`+20 pts`**
  - Resource Review (`RESOURCE_REVIEW`): **`+15 pts`**
  - Complete Material (`MATERIAL_COMPLETED`): **`+10 pts`**
  - Complete AI Quiz (`QUIZ_COMPLETED`): **`+10 pts`**
  - Casual Chat Messages: **`0 pts`** (Spam prevention)
- **Anti-Abuse Safeguards in Doubts:**
  - Self-answer par 0 points.
  - Daily doubt cap: Max 5 solutions / 100 points per day.
  - Anti-collusion: Ek hi student pair aapas me din me 2 se zyada rewarded doubt exchange nahi kar sakta.
  - Quality check: Minimum 15 characters and 3 distinct words required.

---

### 🟢 Module 7: Event-Driven Automation via Django Signals
- **Files:** `hub/signals.py`

Hamara code clean aur decoupled hai. Views ke andar points awarding ka bulky logic nahi hai. Everything is triggered automatically via Django Signals:

```python
# Study Material Publish / Unpublish / Moderate
@receiver(post_save, sender=StudyMaterial)
def sync_study_material_points(sender, instance, **kwargs):
    if instance.is_published and not instance.is_flagged:
        award_points(..., POINTS_NOTE_SHARED)
    else:
        revoke_points_for_object("StudyMaterial", instance.pk, reason="Resource hidden")

# Delete hone par auto-deduction
@receiver(post_delete, sender=StudyMaterial)
def revoke_deleted_material_points(sender, instance, **kwargs):
    revoke_points_for_object("StudyMaterial", instance.pk, reason="Deleted by owner")

# Resource review submit hone par
@receiver(post_save, sender=MaterialReview)
def sync_material_review_points(...) -> +15 pts

# Material mark complete hone par
@receiver(post_save, sender=LearningProgress)
def sync_learning_progress_points(...) -> +10 pts (Incomplete karne par auto-reversal)

# AI Quiz complete hone par
@receiver(post_save, sender=QuizAttempt)
def sync_quiz_attempt_points(...) -> +10 pts
```

---

### 🟢 Module 8: Live Leaderboard, Badges & Daily Streak Engine
- **Files:** `hub/services.py` (`get_leaderboard`, `get_user_streak_days`, `get_user_achievements`), `templates/hub/leaderboard.html`

1. **Leaderboard Ranking Algorithm:**
   Data directly `PointsTransaction` ledger se aggregate hota hai:
   - Priority 1: `total_points` (Descending)
   - Priority 2: `notes_count` (Descending)
   - Priority 3: `accepted_solutions_count` (Descending)
   - Priority 4: `username` (Alphabetical order)
2. **Dynamic Tiers & Badges:**
   - `total_points >= 120`: 👑 **Grandmaster Mentor** (`tier-gold`)
   - `notes_count >= 2`: 📚 **Top Note Sharer** (`tier-emerald`)
   - `accepted_solutions_count >= 2`: 💡 **Doubt Solver** (`tier-cyan`)
   - Default: 🚀 **Active Scholar** (`tier-indigo`)
3. **Consecutive Daily Streak Engine (`get_user_streak_days`):**
   - User ke 7 distinct activities (StudyMaterial, DiscussionMessage, AcademicDoubt, DoubtReply, LearningProgress, MaterialReview, QuizAttempt) ke timestamps ko local calendar date me convert karta hai.
   - Ek `active_dates` set banata hai.
   - Ek while-loop cursor `today` se shuru hokar ek-ek din peeche (`timedelta(days=1)`) scan karta hai.
   - Jis din gap milta hai, loop terminate ho jata hai aur exact streak count return hoti hai. Minimum streak 1 hoti hai.

---

## 4. Exact File & Code Ownership

Agar viva me examiner bole: *"Code khol ke dikhao kahan likha hai"*, toh yeh exact locations batana:

| Component | Exact File Path | Key Functions / Classes |
| :--- | :--- | :--- |
| **Document Parser** | `hub/services.py` (Lines 36–89) | `extract_text_from_upload`, `_extract_docx`, `_extract_pptx` |
| **Dual AI Engine** | `hub/services.py` (Lines 153–248) | `learning_assist`, `local_learning_assist`, `_generate_local_quiz` |
| **Quiz Auto-Grader** | `hub/services.py` (Lines 195–218) & `hub/views.py` (Lines 613–631) | `grade_quiz`, `parse_quiz_result`, `grade_quiz_view` |
| **Points Ledger** | `hub/services.py` (Lines 253–378) | `award_points`, `revoke_points_transaction`, `create_admin_adjustment` |
| **Academic Doubts Reward** | `hub/services.py` (Lines 380–512) | `accept_doubt_solution` (Anti-abuse & collusion checks) |
| **Django Signals** | `hub/signals.py` (Lines 1–101) | `sync_study_material_points`, `sync_material_review_points`, etc. |
| **Leaderboard & Streaks** | `hub/services.py` (Lines 650–779) | `get_leaderboard`, `get_user_streak_days`, `get_user_achievements` |
| **Models** | `hub/models.py` (Lines 230–292) | `AIUsage`, `QuizAttempt`, `PointsTransaction`, `ContentReport` |
| **UI Templates** | `templates/hub/` | `ai_studio_v2.html`, `quiz_results.html`, `leaderboard.html` |
| **Deployment** | `Dockerfile` & `study_platform/settings.py` | Python 3.13-slim, WhiteNoise, Daphne ASGI runner |

---

## 5. Top 15 Tricky Viva Questions & Answers

### Q1: User Profile me `points` integer field rakhne ke bajaye alag `PointsTransaction` table kyu banaya?
**Answer:**  
> *"Sir, direct profile integer field me race conditions hoti hain aur historical audit trail nahi hota. Agar kisi student ke 150 points hain, toh hum verify nahi kar sakte ki wo points kis activity se aaye. Maine financial accounting principles follow karke ek **double-entry ledger** banaya hai. Har transaction ka reason, related object, aur timestamp record hota hai. Isse fraud detection, moderator revocation, aur transparency 100% ensure hoti hai."*

---

### Q2: Agar 2 users ek hi second me answer accept karein ya multiple tabs se request karein, toh duplicate points kaise rokte ho?
**Answer:**  
> *"Maine **Idempotency** aur **Database Transactions** implement kiye hain:  
> 1. Har transaction ka ek deterministic `transaction_key` generate hota hai (jaise `DOUBT_SOLVED:AcademicDoubt:14`).  
> 2. Code me `transaction.atomic()` aur `select_for_update()` use kiya gaya hai jo database row ko lock karta hai.  
> 3. `get_or_create(transaction_key=key)` hone ki wajah se agar request duplicate bhi ho jaye, tab bhi unique database constraint ke karan second transaction create hi nahi hoti."*

---

### Q3: Agar user 500 pages ki heavy PDF upload kare toh server crash hone se kaise bachega?
**Answer:**  
> *"3 layers of defense hain:  
> 1. `extract_text_from_upload` me `BytesIO` use karke memory stream read hoti hai.  
> 2. `settings.py` me `FILE_UPLOAD_MAX_MEMORY_SIZE = 15MB` set hai.  
> 3. Text extraction ke baad strict slice `[:50_000]` characters apply hoti hai. Agar file 500 pages ki bhi ho, tab bhi first 50k characters hi memory me process hote hain, jisse RAM exhaust nahi hoti aur LLM token overflow nahi hota."*

---

### Q4: Agar internet disconnect ho jaye ya OpenAI API key expire ho jaye toh aapka AI Studio fail ho jayega?
**Answer:**  
> *"Nahi Sir, bilkul fail nahi hoga! Maine **Dual-Engine Graceful Fallback Architecture** design kiya hai. Function `learning_assist()` pehle try-except block me OpenAI API check karta hai. Agar key absent hai ya API timeout/error deta hai, toh code instantly switch hokar `local_learning_assist()` ko delegate kar deta hai jo pure Python regex NLP par under 5 milliseconds me offline result deliver karta hai."*

---

### Q5: Aapka local NLP fallback algorithm kaise kaam karta hai bina kisi heavy library ke?
**Answer:**  
> *"Maine lookbehind regex `r'(?<=[.!?])\s+'` use karke source text ko sentence boundaries par tokenise kiya hai. Phir irrelevant short fragments (<12 chars) ko filter karke salient sentences nikalte hain. Summary ke liye top salient sentences combine hote hain, Revision Questions ke liye sentences ko question stems me wrap kiya jata hai, aur Quiz ke liye automated distractor generator function `_generate_local_quiz()` structured multiple choice options create karta hai."*

---

### Q6: Students leaderboard par points spam karne ke liye ek dusre ke doubts ko collusion karke accept kar sakte hain? Usse kaise roka?
**Answer:**  
> *"Iske liye maine `accept_doubt_solution()` function me 5 strict anti-abuse rules lagaye hain:  
> 1. **No Self-Awards:** Student apne hi answer ko accept karke points nahi le sakta.  
> 2. **Quality Barrier:** Answer me kam se kam 15 characters aur 3 distinct words hone chahiye.  
> 3. **Daily Cap:** Ek student din me maximum 5 solutions (100 points) hi earn kar sakta hai.  
> 4. **Anti-Collusion Pair Limit:** Ek hi do students ka pair ek din me maximum 2 accepted solutions exchange kar sakta hai. Third attempt par system block kar deta hai.  
> 5. **Moderator Revocation:** Agar koi fraud report hota hai, toh moderator one-click me points revoke kar sakta hai."*

---

### Q7: Quiz attempt karte time student HTML inspect karke JavaScript ya Form se correct answer dekh sakta hai kya?
**Answer:**  
> *"Bilkul nahi Sir. Jab quiz generate hota hai, toh raw JSON frontend ko bhejne ke bajaye backend par **`request.session['pending_quiz']`** me store kiya jata hai. HTML form me sirf question aur option text render hota hai; `correct_answer` frontend ke DOM me exist hi nahi karta. Jab user answer submit karta hai tabhi backend session pop karke answer compare karta hai."*

---

### Q8: Django Signals kyu use kiye? Direct Views me points award kyu nahi kiya?
**Answer:**  
> *"Signals use karne se **Separation of Concerns (SoC)** aur **Loose Coupling** achieve hoti hai. Agar kal ko hum mobile app banate hain ya REST API add karte hain ya Django admin se note publish karte hain, toh views ko touch kiye bina automatic database signals (`post_save`, `post_delete`) ensure karenge ki points ledger 100% sync rahe. Single point of truth maintain rehta hai."*

---

### Q9: Jab user material delete karta hai, toh points kaise adjust hote hain?
**Answer:**  
> *"`hub/signals.py` me `@receiver(post_delete, sender=StudyMaterial)` trigger hota hai. Wo `revoke_points_for_object('StudyMaterial', instance.pk)` call karta hai. Original transaction ko `REVOKED` mark kiya jata hai aur ek negative entry create hoti hai (`-25 pts`). Is tarah user ki net balance sahi ho jati hai aur history bhi preserve rehti hai."*

---

### Q10: Streak calculation kaise hoti hai? Agar user ne sirf login kiya ho toh?
**Answer:**  
> *"`get_user_streak_days()` function user ke actual study actions (notes upload, doubt replies, discussion messages, quiz attempts, material completion) ke created_at dates ko collect karta hai. Loop current date se start hota hai aur daily step-by-step peeche jata hai. Jab tak continuous dates milti hain streak increment hoti hai. Agar user ne aaj login kiya hai toh minimum streak 1 hoti hai."*

---

### Q11: Leaderboard calculation database par heavy query kyu nahi banti?
**Answer:**  
> *"Maine `select_related('profile')` use kiya hai aur `PointsTransaction` model par `user` aur `created_at` par compound database indexes lagaye hain (`indexes = [models.Index(fields=['user', '-created_at'])]`). Isse aggregated sums (`aggregate(Sum('points'))`) indexes ke through memory-efficiently execute hote hain."*

---

### Q12: WhiteNoise kyu use kiya jab standard Django static files already hoti hain?
**Answer:**  
> *"Production me standard Django `runserver` static files serve karne ke liye optimize nahi hota. WhiteNoise Django application ke andar hi static files ko Gzip/Brotli compression aur unique hash headers ke saath directly memory se serve karta hai bina Nginx setup ki requirement ke."*

---

### Q13: `Dockerfile` me CMD me `python manage.py runserver` kyu nahi likha?
**Answer:**  
> *"Kyunki hamara project real-time WebSockets aur Django Channels use karta hai. Standard `runserver` sirf synchronous WSGI HTTP requests handle karta hai. Production container me humne **Daphne ASGI** server use kiya hai (`daphne -b 0.0.0.0 -p 8000 study_platform.asgi:application`), jo HTTP aur WebSockets dono ko asynchronous event loop par high performance ke sath handle karta hai."*

---

### Q14: Agar moderator kisi user ke points manually adjust karna chahe toh kya system allow karta hai?
**Answer:**  
> *"Haan Sir, `create_admin_adjustment()` function banaya hai. Staff user reason aur amount input karke positive ya negative adjustment create kar sakta hai. Yeh bhi `ADMIN_ADJUSTMENT` activity type ke sath ledger me transparently log hota hai, jisme moderator ka username aur audit reason store hota hai."*

---

### Q15: Word doc (`.docx`) aur PowerPoint (`.pptx`) me text extraction ke time tables ko kaise handle kiya hai?
**Answer:**  
> *"`_extract_docx()` me normal paragraphs ke baad `doc.tables` loop hota hai jahan each row ke cells ka text extract kiya jata hai. Same way me `_extract_pptx()` me each slide ke shapes check hote hain; agar shape ke paas `has_text_frame` hai toh paragraph text nikalta hai, aur agar shape `has_table` hai toh table ke row cells ka text extract hota hai."*

---

## 6. Live Demo Script (Presentation Flow)

Jab screen share karke examiner ko demo dikhana ho, toh yeh sequence follow karna:

```
Step 1: Open AI Study Studio (http://127.0.0.1:8000/ai-studio/)
  │
  ├─ Action: Ek sample paragraph paste karo (ya uploaded note select karo).
  ├─ Action: "Create a concise summary" select karke "Generate study aid" click karo.
  └─ Explanation: "Sir, yeh dekhiye instantly AI ne key concepts summarize kar diye.
                  Agar API key nahi hogi tab bhi local deterministic engine same instant response dega."

Step 2: Interactive Quiz Demonstration
  │
  ├─ Action: Dropdown se "Auto-graded practice quiz" select karo aur generate dabao.
  ├─ Explanation: "Backend ne structured JSON format me 5 questions generate kiye hain jo
                  security ke liye session me staged hain."
  ├─ Action: Quiz me 2 correct aur 1 wrong option select karke "Submit & auto-grade" click karo.
  └─ Explanation: "Yeh dekhiye results screen par green aur red indicators ke sath detailed
                  explanation aayi, score calculate hua, aur background me QuizAttempt create hua."

Step 3: Gamified Points Ledger Check (http://127.0.0.1:8000/points-history/)
  │
  ├─ Action: Points History page open karo.
  └─ Explanation: "Notice kijiye, humne koi manual points view call nahi kiya!
                  Django Signals ne QuizAttempt detect karke automatically +10 pts ki
                  immutable PointsTransaction ledger entry record kar di with timestamp & key."

Step 4: Live Leaderboard (http://127.0.0.1:8000/leaderboard/)
  │
  ├─ Action: Leaderboard page open karo.
  └─ Explanation: "Top students dynamic sorting se rank hue hain based on Total Points,
                  Notes Shared, aur Solved Doubts. Sath hi unke Dynamic Badges
                  (Grandmaster Mentor / Doubt Solver) aur Daily Streaks visible hain."
```

---

🎯 **Pro-Tip for Viva:**  
Agar examiner pooche *"Kya tumne sach me yeh khud banaya hai?"* — Seedha bolna:  
*"Sir, aap `hub/services.py` ka `accept_doubt_solution` ya `hub/signals.py` ka code khol lijiye, mai line-by-line dry-run karke dikha deta hoon!"*  
Yeh sunte hi examiner 100% impress ho jayega!

