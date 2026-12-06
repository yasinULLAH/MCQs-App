# 📚 YasinMCQs Pro — Advanced Bilingual Study Platform

### یاسین ایم سی کیوز پرو — جدید دو لسانی مطالعہ پلیٹ فارم

> **English:** A complete, offline-first MCQ study platform with 41,744 bilingual questions, practice mode, flashcards, timed quizzes, analytics, notes, bookmarks, achievements, and full local data ownership.
>
> **اردو:** 41,744 دو لسانی سوالات، مشق، فلیش کارڈز، ٹائم والے کوئز، تجزیات، نوٹ، بک مارک، کامیابی کے نشان اور مکمل مقامی ڈیٹا کے ساتھ ایک جامع مطالعہ پلیٹ فارم۔
>
> **Legacy name:** PakMCQs Pro — all earlier documentation and features are retained and expanded here.

**Documentation set:**
- 📘 `readme.md` — this complete bilingual documentation.
- 🧩 [`FEATURES.md`](FEATURES.md) — comprehensive feature, function, and module report.
- 🇵🇰 [`CLIENT-README.md`](CLIENT-README.md) — simple, non-technical Urdu handbook for clients and end users.

---

## 📑 Table of Contents

1. [Overview](#1-overview)
2. [Who This App Is For](#2-who-this-app-is-for)
3. [Feature Highlights](#3-feature-highlights)
4. [Complete Screen-by-Screen Guide](#4-complete-screen-by-screen-guide)
5. [End-to-End Workflows](#5-end-to-end-workflows)
6. [Question Bank & Categories](#6-question-bank--categories)
7. [Bilingual Pairing & RTL](#7-bilingual-pairing--rtl)
8. [Progress, Streaks & Achievements](#8-progress-streaks--achievements)
9. [Search, Filters & Sorting](#9-search-filters--sorting)
10. [Quiz Engine Rules](#10-quiz-engine-rules)
11. [Data Storage & Privacy](#11-data-storage--privacy)
12. [Backup, Restore, Import & Export](#12-backup-restore-import--export)
13. [PWA, Offline & Installation](#13-pwa-offline--installation)
14. [Keyboard Shortcuts & Accessibility](#14-keyboard-shortcuts--accessibility)
15. [Project Structure](#15-project-structure)
16. [Installation & Deployment](#16-installation--deployment)
17. [Configuration Reference](#17-configuration-reference)
18. [Question Data Format](#18-question-data-format)
19. [Customization](#19-customization)
20. [Performance](#20-performance)
21. [Browser Support](#21-browser-support)
22. [Troubleshooting](#22-troubleshooting)
23. [FAQ](#23-faq)
24. [Known Limitations](#24-known-limitations)
25. [Roadmap](#25-roadmap)
26. [Contributing](#26-contributing)
27. [License & Data Attribution](#27-license--data-attribution)
28. [Support & Contact](#28-support--contact)
29. [Acknowledgments](#29-acknowledgments)
30. [Project Stats & LinkedIn Post](#30-project-stats--linkedin-post)
31. [Urdu Documentation / اردو دستاویز](#31-urdu-documentation--اردو-دستاویز)
32. [Appendices](#32-appendices)

---

# PART 1 — ENGLISH DOCUMENTATION

## 1. Overview

**YasinMCQs Pro** is a modern, offline-first study application for Multiple Choice Questions (MCQs). It is built as a single-page web app and can be installed on a phone or desktop like a native application.

The app contains **41,744 bilingual questions** (English and Urdu) across **9 categories**. It gives learners a complete study loop:

1. Read a question.
2. Answer it.
3. Get instant feedback.
4. Review the correct answer.
5. Save difficult questions.
6. Write personal notes.
7. Revise with flashcards.
8. Test with a timed quiz.
9. Track progress with analytics.
10. Back up everything locally.

The app has **no login, no server account, no cloud database, and no telemetry**. All progress is stored in the user’s own browser/device.

> **Important:** The application is local-first. Progress does not automatically sync between devices. Use the built-in backup/restore system to move progress.

### Current app identity

| Item | Value |
|---|---|
| App title | YasinMCQs Pro — Advanced Study Platform |
| Legacy title | PakMCQs Pro |
| Creator | Yasin Ullah — Pakistani Developer |
| Question source file | `data/mcqs_bilingual_sequential2.json` |
| Questions | 41,744 |
| Raw options | 247,459 |
| Categories | 9 |
| Languages | English, Urdu |
| Storage | IndexedDB + localStorage |
| Backend | None |
| Installable | Yes (PWA) |
| Offline | Yes, after the first successful load |

---

### Technology Stack & Architecture

| Technology | Purpose |
|---|---|
| 🌐 **HTML5** | Structure and markup |
| 🎨 **CSS3 with Custom Properties** | Styling, dark mode, responsive layout, print styles |
| ⚡ **Vanilla JavaScript (ES6+)** | Core application logic, quiz engine, storage, UI rendering |
| 💾 **IndexedDB** | Local question-chunk cache and user data stores |
| 🧩 **Web APIs** | Search, storage, file download, print, keyboard, PWA |
| 📱 **Progressive Web App** | Manifest, service worker, offline caching, installability |
| 📊 **Chart.js (CDN)** | Analytics charts with a no-library fallback |
| 🛠️ **Workbox (CDN)** | Service-worker precaching and runtime caching |
| 🗂️ **localStorage** | Preferences, streak metadata, and answer/bookmark mirrors |
| 📦 **Static JSON** | 41,744-question bilingual question bank |

**Architecture:** A static, single-page application with no backend. The browser fetches the JSON question bank, normalizes it, caches it in IndexedDB, and renders every screen client-side. All user data stays on the device.

---

## 2. Who This App Is For

- Students preparing for CSS, PMS, FPSC, PPSC, NTS, ETEA, and other competitive exams.
- University admission test candidates (MDCAT, ECAT, etc.).
- School, college, and academy students.
- Teachers who want a ready-made practice bank.
- Parents who want to monitor practice progress.
- Self-learners who want a structured revision system.
- Coaching centres that want an offline-capable practice tool.

### User model

This is a **single-user local application**:

- No sign-up.
- No login.
- No separate admin/teacher/student roles.
- One progress profile per browser/device.
- Multiple people can use the same device, but they share one profile unless they use separate devices or separate browser profiles.

If you distribute the app to students, each student’s progress stays on that student’s own device.

---

## 3. Feature Highlights

| Area | What it does |
|---|---|
| **Dashboard** | Five KPI cards: total bank, answered, accuracy, streak, daily goal. |
| **Practice** | Instant-feedback question cards with filters, search, sorting, pagination, notes, bookmarks, and translation. |
| **Question bank** | 41,744 bilingual questions in 9 categories, with answer-key detection and cleanup. |
| **Search** | Search question text, options, notes, numeric IDs, and `#ID`. |
| **Filters** | Status, language, category, sorting, page size, jump-to-ID, reset. |
| **Bilingual mode** | English↔Urdu pairing and per-question translation. |
| **Bookmarks** | Save questions for revision, quizzes, and flashcards. |
| **Notes** | Private per-question notes with search and export support. |
| **Flashcards** | Reveal-answer study mode with four pools and translation. |
| **Quiz builder** | 10/25/50/100 presets, custom count, time limit, pool, mode, language, category, option shuffle. |
| **Quiz engine** | Timer, flagging, navigator, previous/next, clear choice, auto-submit, keyboard shortcuts. |
| **Results** | Score, percentage, correct/incorrect/skipped, time, motivational message. |
| **Review** | All/incorrect/correct/skipped/flagged filters, retake wrong, print. |
| **Analytics** | Time-filtered KPIs, 7-day activity chart, category accuracy chart, category table, quiz history. |
| **Achievements** | Nine milestones for volume, accuracy, streaks, and quiz excellence. |
| **Streaks & goal** | Consecutive-day tracking and configurable daily target. |
| **Custom questions** | Add your own MCQs with four options, correct answer, and category. |
| **Import** | Bulk-import a JSON question array. |
| **Backup** | Full JSON backup of progress, notes, history, settings, and custom questions. |
| **Restore** | Restore a backup on the same or another device. |
| **Exports** | JSON backup and CSV progress report. |
| **Data tools** | Clear incorrect answers, reload source data, reset all progress. |
| **PWA** | Installable app with offline cache and update flow. |
| **Theme** | Light/dark mode with persistence. |
| **Responsive UI** | Desktop, tablet, and mobile layouts. |
| **RTL** | Full right-to-left rendering for Urdu. |
| **Print** | Print practice cards and quiz review. |
| **Keyboard** | `/`, `T`, `1–5`, `A–E`, arrows, `F`, `Space`, `Esc`. |
| **Privacy** | No login, no tracking, no ads, no cloud. |

### Classic feature list (retained from the original README)

| English | اردو |
|---|---|
| 📊 Real-time Progress Tracking | ریئل ٹائم پیش رفت کی نگرانی |
| 🔖 Smart Bookmarking System | ذہین بک مارکنگ سسٹم |
| 🏆 Multiple Quiz Modes | متعدد کوئز موڈز |
| 📈 Detailed Performance Analytics | تفصیلی کارکردگی کا تجزیہ |
| 🔍 Advanced Search & Filtering | ایڈوانسڈ سرچ اور فلٹرنگ |
| 🌙 Dark/Light Theme Toggle | ڈارک/لائٹ تھیم ٹوگل |
| 💾 Offline Data Storage | آف لائن ڈیٹا اسٹوریج |
| 📱 Responsive Design | ریسپانسو ڈیزائن |
| ⚡ Quick Quiz (10 questions) | فوری کوئز (10 سوال) |
| 📚 Standard Quiz (25 questions) | معیاری کوئز (25 سوال) |
| 🎯 Comprehensive Quiz (50 questions) | جامع کوئز (50 سوال) |
| ⚙️ Custom Quiz Settings | کسٹم کوئز سیٹنگز |
| ⏱️ Timer Options | ٹائمر آپشنز |
| 🔥 Study Streak Tracking | مطالعہ کی لگاتار نگرانی |
| 📈 Performance Charts | کارکردگی کے چارٹس |
| 🎖️ Achievement Badges | کامیابی کے بیجز |
| 📋 Progress Export | پیشرفت کی ایکسپورٹ |
| 🔄 Data Reset Options | ڈیٹا ری سیٹ آپشنز |
| 📊 Category-wise Analysis | کیٹگری کے حساب سے تجزیہ |

### Classic Advanced Features (retained)

| Feature | Description |
|---|---|
| 🔍 **Smart Search** | Global search across all questions, options, notes, and IDs |
| 🏷️ **Category Filtering** | Filter by subject, language, status, bookmarks, or notes |
| 📊 **Progress Analytics** | Detailed performance insights, streaks, and category accuracy |
| 🎨 **Theme Customization** | Dark/light mode switching with persistence |
| 🌐 **Bilingual Translation** | English↔Urdu paired questions |
| 🃏 **Flashcards** | Active-recall revision mode |
| 🖨️ **Print & Export** | Printable reviews and CSV/JSON exports |

### Classic Performance Features (retained)

| Feature | Benefit |
|---|---|
| ⚡ **Lazy Loading** | Fast initial UI; charts and views render on demand |
| 💾 **IndexedDB Caching** | Offline functionality and fast repeat loads |
| 🔄 **Efficient Rendering** | Pagination and targeted card refresh keep the UI smooth |
| 📱 **Mobile Optimized** | Responsive layouts for phones and tablets |
| 🧩 **Chunked Question Bank** | 2,500 questions per chunk for manageable storage |
| 🔎 **Debounced Search** | Prevents expensive filtering on every keystroke |

---

## 4. Complete Screen-by-Screen Guide

### 4.1 Header / App Shell

The sticky header is always available.

| Element | Purpose |
|---|---|
| **Brand / logo** | Returns to the Practice view. |
| **Total badge** | Shows the loaded question count (e.g. 41,744). |
| **Search box** | Searches questions, options, notes, and IDs. |
| **Clear button (×)** | Clears the search. |
| **Search button (/)** | Runs the search / shows the shortcut. |
| **Practice tab** | Main study screen. |
| **Flashcards tab** | Active-recall deck. |
| **Quiz tab** | Quiz configuration, active quiz, and review. |
| **Analytics tab** | Performance dashboard. |
| **Tools tab** | Custom questions, goals, backup, import, reset. |
| **Collapse button** | Hides/shows the KPI panel. |
| **Theme button** | Switches light/dark mode. |
| **New Quiz button** | Opens the quiz configuration modal. |

### 4.2 KPI Dashboard

The collapsible statistics panel contains:

1. **Total Bank** — number of questions loaded.
2. **Answered** — unique questions answered.
3. **Accuracy** — correct ÷ answered.
4. **Study Streak** — consecutive active days.
5. **Daily Goal** — today’s answered count / target.

Below the cards:

- **Streak banner** — motivational message.
- **Inline badges** — first four achievements and unlock count.
- Progress bars for overall answered and daily goal.

The panel updates after every answer, quiz, flashcard “Got It”, goal change, import, custom question, and reset.

### 4.3 Practice View

#### Toolbar

**Status filter:** All, Unanswered, Correct, Incorrect, Bookmarked, With Notes.

**Language filter:** All Lang, English, Urdu.

**Category filter:** All Categories + 9 subjects with live counts.

**Sort order:** ID ascending, ID descending, Unanswered first, Incorrect first, Random.

**Page size:** 10, 20, 50, 100.

**Jump #ID:** Enter a question number and press Go.

**Quiz Incorrect:** Opens a quiz using only wrong answers.

**Reset Filters:** Restores the default filters; does not delete progress.

#### Results bar

Shows the current range, e.g. “Showing 1–20 of 41,744 questions,” plus shortcut hints.

#### Question card

Each card shows:

- `#ID`
- Language badge (`EN` / `UR`)
- Category badge
- `Custom` badge when applicable
- `Correct` / `Incorrect` status
- `No Answer Key` warning when applicable
- Translation button (only when a bilingual pair exists)
- Note button
- Bookmark button
- Question text (RTL for Urdu)
- Translation box (when expanded)
- Four or more option buttons with positional letters
- Feedback box
- Correct option reveal
- Source note (when available)
- Note preview/editor

#### Answer behavior

1. Click an option.
2. The answer is recorded with a timestamp.
3. Options lock.
4. Feedback appears immediately.
5. If wrong, the correct option is shown.
6. **Try Again** clears only that answer.

#### Question edge cases

- **No answer key:** answer is recorded but correctness is unknown; the question is excluded from quizzes.
- **Already answered:** options are disabled until Try Again.
- **Custom question:** marked with a Custom badge.
- **Multiple/extra options:** the normalizer keeps the intended set and removes separators/noise.
- **Label leftovers:** option letters are generated positionally, so `A / B / C / D` are never duplicated by source labels.

#### Pagination

First, previous, nearby pages, next, and last. Changing page preserves filters.

### 4.4 Flashcards View

**Controls:**

- Pool: Current Filtered Bank, Bookmarked Questions, Incorrect Questions, Unanswered Questions.
- Language: All Languages, English Only, Urdu Only.
- Shuffle Deck.
- Counter: current / total.

**Card actions:**

- Click card or press Space to reveal the answer.
- Translate to show the paired language.
- Bookmark.
- Needs Review (adds bookmark).
- Got It (records study activity).
- Previous / Next.

**Deck limit:** 200 cards.

**Important behavior:** “Got It” records daily activity and streak but does **not** mark the question as answered in the practice bank. Accuracy and answered counts therefore do not change from flashcards.

### 4.5 Quiz View

#### Configuration modal

| Field | Options |
|---|---|
| Preset | 10 / 25 / 50 / 100 |
| Question count | 1–200 |
| Time limit | None / 5 / 10 / 20 / 30 / 60 minutes |
| Question source | All / Unanswered / Incorrect / Bookmarked |
| Evaluation mode | Practice (instant feedback) / Exam (graded on submit) |
| Language | All / English / Urdu |
| Category | All + 9 subjects |
| Shuffle options | On/Off |

**Eligibility:** only questions with a detected answer key can be used in quizzes.

**Sampling:** random selection from the matching pool, capped by the requested count.

#### Active quiz

- Header: mode, question number, answered count.
- Timer: elapsed or time left.
- Timer warning: 2 minutes (warning), 30 seconds (critical).
- Auto-submit at zero.
- Flag button.
- Finish & Grade button.
- Exit button (confirmation required).
- Progress bar.
- Question text and options.
- Practice-mode feedback.
- Previous / Next.
- Clear Choice (exam mode only).
- Question navigator palette with current/answered/flagged states.
- Keyboard: 1–5 / A–E, arrows, F.

#### Results modal

- Score: correct / total.
- Percentage.
- Correct, incorrect, skipped, time.
- Motivational message.
- Retake Same.
- Review Wrong.
- Review All.

#### Review screen

- Score summary and time.
- Filters: All, Incorrect, Correct, Skipped, Flagged.
- Full question and options.
- Correct answer highlighted.
- Wrong choice highlighted.
- Retake Wrong Only.
- Print Review.
- New Quiz.

### 4.6 Analytics View

**Time filter:** All Time, Last 30 Days, Last 7 Days, Today.

**KPI cards:**

1. Average accuracy.
2. Answered count.
3. Best streak + current streak.
4. Study time estimate.
5. Quizzes completed + bookmarks/notes.

**Charts:**

- 7-Day Study Activity (answered vs correct).
- Category Accuracy (horizontal bars).

**Tables:**

- Category Breakdown: category, answered, correct, accuracy.
- Recent Quiz History: date, mode, score, time.

**Achievements grid:** 9 milestone cards with progress bars.

**Exports:**

- Export JSON (full backup).
- Export CSV (answered-question report).

### 4.7 Tools View

#### Add Custom MCQ

Fields:

- Question.
- Option A.
- Option B.
- Option C (optional).
- Option D (optional).
- Correct option.
- Category.

Validation: question required, at least two options, valid correct index. The new question is assigned the next ID and stored as a custom record.

#### Study preferences

- Daily goal (5–500).
- Update Goal button.

#### Backup & restore

- Download Full Backup (.json).
- Restore Backup (.json).

#### Import

- Import MCQs JSON (array of question objects).

#### Danger zone

- Clear Incorrect Answers.
- Reload Source JSON.
- Reset All Progress.

Each destructive action asks for confirmation.

**Exact scopes:**

| Action | What it removes | What it keeps |
|---|---|---|
| Clear Incorrect Answers | Wrong answer records | Correct answers, bookmarks, notes, history, custom questions |
| Reload Source JSON | Nothing (re-fetches/re-indexes base data) | Answers, bookmarks, notes, history, custom questions |
| Reset All Progress | Answers, bookmarks, notes, quiz history, streak, daily activity | Custom/imported questions, theme, daily goal, page-size preferences |

### 4.8 Modals, Toasts, Loading & Scroll

- **Modal system:** quiz configuration, quiz result, confirmation.
- **Toast system:** success, error, warning, info messages; auto-dismiss after ~2.8 seconds.
- **Loading overlay:** shows setup messages, hides after load, retry button on failure.
- **Scroll-to-top button:** appears after scrolling down.
- **Empty states:** shown when no questions match or no quiz is active.

### 4.9 Print

Print styles:

- Hide header, toolbar, pagination, scroll button, toasts, actions, footer, and KPI panel.
- White background and black text.
- Avoid breaking cards across pages.
- Available for practice cards and quiz review.

### 4.10 Footer

The footer shows the app name, the “Advanced Bilingual Study Platform” description, and the creator credit (“Created by Yasin Ullah — Pakistani Developer”). It is hidden in print.

### 4.11 Responsive Layout

- Desktop: 5 KPI columns and a two-column quiz layout (question + navigator).
- Tablet: 3 KPI columns; quiz layout becomes single-column.
- Mobile: 2 KPI columns; header wraps; search and tabs take full width; quiz navigator moves below the question.

---

## 5. End-to-End Workflows

### 5.1 First run

1. Open the app URL.
2. Loading overlay appears.
3. The app fetches `data/mcqs_bilingual_sequential2.json`.
4. Questions are normalized and cached in IndexedDB in 2,500-question chunks.
5. User state is loaded from IndexedDB/localStorage.
6. Category selects are populated.
7. KPI dashboard renders.
8. Practice view opens.

### 5.2 Daily practice

1. Open Practice.
2. Choose language and category.
3. Choose “Unanswered” or “Incorrect.”
4. Answer questions.
5. Read feedback.
6. Retry wrong answers.
7. Add notes/bookmarks.
8. Check the daily goal.

### 5.3 Flashcard revision

1. Open Flashcards.
2. Choose a pool.
3. Reveal answers one by one.
4. Mark “Needs Review” or “Got It.”
5. Shuffle and repeat.

### 5.4 Mock exam

1. Open Quiz.
2. Choose Full Mock Exam (100) or a custom count.
3. Set 60 minutes.
4. Choose Exam mode.
5. Submit.
6. Review wrong answers.
7. Retake wrong only.

### 5.5 Add a custom question

1. Open Tools.
2. Fill the Add Custom MCQ form.
3. Choose the correct option and category.
4. Save.
5. The question is immediately available in Practice, Quiz, and Flashcards.

### 5.6 Backup and restore

1. Open Tools.
2. Download Full Backup.
3. Store the file safely.
4. To restore, choose the file in Restore Backup.
5. The UI refreshes with the restored data.

### 5.7 Update the app

1. Replace the changed files.
2. Rebuild/update `sw.js` (or run the PWA build script).
3. Reload the app; the new service worker activates.
4. If the old version persists, hard-refresh or clear the site cache.

---

## 6. Question Bank & Categories

### Categories

1. Pakistan Studies
2. Islamic Studies
3. Science & Tech
4. Computer & IT
5. Geography
6. Mathematics
7. English & Grammar
8. Current Affairs
9. General Knowledge

### Category inference

If a question has no explicit category, the app classifies it using keyword patterns for each subject. The classifier is heuristic, so occasional misclassification is possible. Custom questions can be assigned a category manually.

### Question normalization

On load, the app:

- Removes separators (`-----`, `=====`, etc.).
- Removes noise lines (`also check:`, `submitted by`, etc.).
- Strips Latin and Urdu option labels (`A.`, `B)`, `اے`, `بی`, `سی`, `ڈی`, `ج`, `ب`, `د`, etc.).
- Requires a separator after a label so ordinary words are not truncated.
- Merges obvious wrapped fragments.
- Discards stray author/credit lines after a complete option set.
- Keeps correct options even beyond the usual four options.
- Detects whether an answer key exists.
- Assigns positional letters A, B, C, D (and E, F… when needed).
- Handles non-breaking spaces and RTL text.

### Answer-key handling

- A question is quiz-eligible only if at least one option has `correct: true`.
- Questions without a key still appear in Practice with a warning.
- If a source question has a correct option beyond the standard options, it is preserved.

---

## 7. Bilingual Pairing & RTL

### Pairing logic

The app checks adjacent IDs:

- If one ID is odd and the next is even (or vice versa), and their languages differ, they are treated as a bilingual pair.
- The translation button appears only for genuine pairs.
- The pair’s question text is shown in a translation box.
- If the current question has been answered, the paired correct answer is shown too.

### RTL behavior

- Urdu question text uses `dir="rtl"`.
- Urdu option buttons reverse their layout.
- Translation boxes align right.
- Urdu line-height is increased for readability.
- The font stack includes Arabic/Urdu-capable fallbacks.

### Mixed-language content

Some questions contain both English and Urdu. The app detects the primary language from the question text and renders accordingly.

---

## 8. Progress, Streaks & Achievements

### Answered

A unique question counts as answered once. Re-answering after “Try Again” replaces the old answer, not adds a second count.

### Accuracy

`Accuracy = correct answers ÷ answered questions × 100`

### Daily goal

- Default: 20 questions/day.
- Range: 5–500.
- Changing the goal does not reset progress.
- Daily activity is stored by date (`YYYY-MM-DD`).

### Streak rules

- First activity sets streak = 1.
- Activity on the next calendar day increments the streak.
- A gap of more than one day resets the streak to 0 on load.
- Best streak is the all-time maximum.

### Achievements

| Achievement | Requirement |
|---|---|
| First Step | 1 answer |
| Warm Up | 25 answers |
| Century Club | 100 answers |
| Dedicated Scholar | 500 answers |
| Grand Master | 1,000 answers |
| Sharp Shooter | 80%+ accuracy with at least 20 answers |
| Consistent | 3-day streak |
| Unstoppable | 7-day streak |
| Quiz Champion | 90%+ in a quiz |

### Study time

Analytics estimates study time from recorded daily activity, with a small fallback based on answered count. It is an estimate, not a stopwatch.

---

## 9. Search, Filters & Sorting

### Search scope

- Question text.
- All option text.
- Personal notes.
- Numeric ID.
- `#ID` format.

### Search behavior

- 180 ms debounce.
- Enter runs immediately.
- Clearing the box restores the filter.
- Search combines with active filters.
- Searching does not change saved answers.

### Filters

- Status: All, Unanswered, Correct, Incorrect, Bookmarked, With Notes.
- Language: All, English, Urdu.
- Category: All + 9.
- Sort: ID ↑, ID ↓, Unanswered first, Incorrect first, Random.
- Page size: 10/20/50/100.
- Jump to ID.

### Persistence

The following are saved locally and restored on reload:

- Status filter.
- Language filter.
- Category filter.
- Sort order.
- Current page.
- Page size.
- Daily goal.
- Theme.
- Statistics panel collapsed state.

---

## 10. Quiz Engine Rules

### Eligibility

- Only questions with a detected answer key.
- Must match selected language/category/pool.
- If no candidates match, the quiz does not start and a toast explains why.

### Sampling

- Candidates are shuffled.
- The first N are selected.
- If fewer candidates exist than requested, the quiz uses all available.

### Modes

**Practice mode**

- Instant feedback after each answer.
- Answer locks after selection.
- Palette shows correct/incorrect.
- Feedback box shows the correct option.

**Exam mode**

- No feedback until submission.
- Answers remain editable.
- Clear Choice available.
- Palette shows answered state only.

### Scoring

- Correct = selected option has `correct: true`.
- Incorrect = answered but wrong.
- Skipped = unanswered.
- Percentage = correct ÷ total questions × 100.

### Timer

- No limit: counts up.
- With limit: counts down.
- Warning at ≤120 seconds.
- Critical at ≤30 seconds.
- Auto-submit at 0.

### Persistence

- Quiz answers are written to overall progress when the quiz is finished/graded.
- Exiting mid-quiz discards that quiz’s answers.
- Finished quizzes are added to quiz history.
- Practice-page answers are saved immediately, independent of quizzes.

### Review

- Review is read-only.
- Filters: All, Incorrect, Correct, Skipped, Flagged.
- “Retake Wrong Only” creates a new quiz from wrong answers.
- “Print Review” opens the browser print dialog.
- “New Quiz” reopens configuration.

---

## 11. Data Storage & Privacy

### Where data lives

| Data | Storage |
|---|---|
| Question chunks | IndexedDB `questionChunks` |
| Custom questions | IndexedDB `customQuestions` |
| Answers | IndexedDB `userAnswers` + localStorage mirror |
| Bookmarks | IndexedDB `bookmarks` + localStorage mirror |
| Notes | IndexedDB `notes` |
| Quiz history | IndexedDB `quizHistory` |
| Study metadata/settings | IndexedDB `settings` + localStorage |
| Theme/filter preferences | localStorage |

### Database

- Name: `YasinMCQsProDB`
- Version: 2
- Object stores: `questionChunks`, `customQuestions`, `userAnswers`, `bookmarks`, `notes`, `quizHistory`, `settings`.

### Privacy

- No login.
- No server.
- No analytics or telemetry.
- No ads.
- No location access.
- No external upload of progress.
- The only network requests are for the app files, the question JSON, and optional CDN libraries (Chart.js, Workbox).
- Data is not encrypted at rest by the app.
- Anyone with access to the device/browser profile can view the progress.
- Clearing site data deletes progress unless a backup exists.

### Security recommendations

- Use a device passcode.
- Back up regularly.
- Do not share backup files publicly.
- On shared devices, use separate browser profiles.
- Rotate any third-party API keys found in optional developer scripts before publishing a fork.

---

## 12. Backup, Restore, Import & Export

### Full backup contents

```json
{
  "app": "YasinMCQs Pro",
  "exportedAt": "ISO date",
  "settings": {},
  "dailyActivity": {},
  "userAnswers": [],
  "bookmarks": [],
  "notes": [],
  "quizHistory": [],
  "customQuestions": []
}
```

### Restore behavior

- Answers: replaced.
- Bookmarks: replaced.
- Notes: replaced.
- Quiz history: replaced.
- Daily activity: replaced.
- Settings: merged.
- Custom questions: missing IDs added; existing IDs skipped.
- Invalid JSON: error toast; valid backups restore whichever collections they contain.

### CSV export columns

`QuestionID, Category, Language, Correct, SelectedIndex, AnsweredAt, Note`

Only answered questions are included.

### Import MCQs

- File must be a non-empty JSON array.
- Each item must have a question and at least two options.
- Invalid items are skipped.
- New IDs are assigned automatically.
- Imported items are stored as custom questions.
- There is no duplicate detection.
- There is currently no UI to delete individual custom/imported questions.

---

## 13. PWA, Offline & Installation

### Components

- `manifest.json` — app name, icons, start URL, standalone display, theme colors.
- `sw.js` — Workbox service worker with precache and runtime caching.
- `pwa-register.js` — registers the service worker and handles updates.
- `offline.html` — fallback page when offline and a document is not cached.
- `assets/icons/` — 8 icon sizes.

### Install

**Android/Chrome:** Menu → “Install app” or “Add to Home screen.”  
**iPhone/Safari:** Share → “Add to Home Screen.”  
**Desktop Chrome/Edge:** Install icon in the address bar.

### Offline behavior

- First successful load caches the app shell and data.
- Subsequent loads work without internet.
- Chart.js and Workbox are loaded from CDNs; after caching they are available offline.
- If the app is opened offline before the first successful load, the offline page appears.

### Updating

- `sw.js` embeds revision hashes for precached files.
- When `index.html` changes, its revision must change too.
- The included build script regenerates the manifest, service worker, and revisions.
- If an old version persists, close and reopen the app, or hard-refresh.

---

## 14. Keyboard Shortcuts & Accessibility

| Shortcut | Action |
|---|---|
| `/` | Focus search |
| `T` | Toggle translation on focused practice card |
| `1–5` / `A–E` | Select quiz option |
| `←` / `→` | Previous/next quiz question |
| `F` | Flag/unflag quiz question |
| `Space` | Reveal flashcard answer |
| `←` / `→` | Previous/next flashcard |
| `Esc` | Close open modal |

Accessibility features:

- Visible focus outlines.
- Semantic buttons.
- ARIA labels on icon buttons.
- Keyboard navigation.
- RTL support.
- Print styles.
- Responsive text sizing.
- High-contrast theme variables.

---

## 15. Project Structure

```
MCQs-App/
├── index.html                         # Main application (UI, styles, logic)
├── manifest.json                      # PWA manifest
├── sw.js                              # Workbox service worker
├── pwa-register.js                    # Service worker registration
├── offline.html                       # Offline fallback page
├── FEATURES.md                        # Comprehensive feature report
├── CLIENT-README.md                   # Simple Urdu client handbook
├── readme.md                          # This bilingual documentation
├── assets/
│   └── icons/                         # Favicon + PWA icons (72–512)
├── data/
│   ├── mcqs_bilingual_sequential2.json  # Active question bank (~28.9 MB)
│   ├── mcqs_bilingual.json              # Earlier bilingual dataset
│   ├── mcqs_data.json                   # English source dataset
│   ├── mcqs_urdu.json                   # Urdu dataset
│   ├── translated_from_sheets.csv       # Translation workflow output
│   ├── for_translation.csv              # Translation workflow input
│   ├── rewritten_mcqs_and_answers.json  # Rewritten question variant
│   ├── rewritten_mcqs_no_ai.json        # Rewritten question variant
│   └── pakmcqs_all_questions*.txt       # Scraped source text
├── scripts/                           # Optional data/build utilities
│   ├── build pwa ... .py              # PWA builder
│   ├── converter.py                   # JSON ↔ CSV translation workflow
│   ├── merger.py / merger2.py         # Bilingual dataset mergers
│   ├── rewrittenqs.py                 # Question rewriter
│   ├── urrewrittenqs.py               # AI-assisted Urdu translation
│   ├── rurn.py                        # NLTK package downloader
│   ├── scrap.py                       # PakMCQs scraper
│   ├── tohtml.py / tohtml2.py         # TXT → JSON converters
│   ├── toword.py                      # TXT → Word exporter
│   └── listmodel.py                   # Gemini model lister
├── archive/                           # Older app versions and exports
└── docs/                              # Developer notes
```

### Legacy file names

The original documentation referenced `mcqs_data.json` and a flat `assets/` folder. Those remain in the repository for history and data-pipeline use. The live app uses `data/mcqs_bilingual_sequential2.json`.

---

## 16. Installation & Deployment

### Prerequisites

- A modern browser (Chrome 80+, Firefox 75+, Safari 13+, Edge 80+).
- JavaScript enabled.
- A local web server or static host.
- Internet for the first load (to fetch the question JSON and optional CDNs).

### Option A — XAMPP / PHP server (recommended for local use)

1. Install XAMPP (or any PHP server).
2. Copy the `MCQs-App` folder into `htdocs`.
3. Start Apache.
4. Open `http://localhost/MCQs-App/`.
5. Wait for the question bank to load.

This matches the current development environment (`C:\phpserver\www\MCQs-App`).

### Option B — PHP built-in server

```bash
cd MCQs-App
php -S localhost:8080
```

Open `http://localhost:8080/`.

### Option C — Static hosting / GitHub Pages

1. Push the repository to GitHub.
2. Enable GitHub Pages for the `main` branch.
3. Open the published HTTPS URL.
4. PWA installation and offline caching work because HTTPS is enabled.

### Option D — Opening `index.html` directly

Not recommended. Browsers may block `fetch()` of the local JSON under `file://`, so the question bank may not load. Use a server.

### Deployment checklist

- [ ] All files uploaded.
- [ ] `data/mcqs_bilingual_sequential2.json` present.
- [ ] `manifest.json` and icons present.
- [ ] `sw.js` and `pwa-register.js` present.
- [ ] HTTPS (or localhost) for PWA.
- [ ] App loads without console errors.
- [ ] Question count appears.
- [ ] Practice, Quiz, Analytics, and Tools open.
- [ ] Backup download works.
- [ ] Test offline mode after the first load.

---

## 17. Configuration Reference

### `CONFIG` object

| Key | Value | Purpose |
|---|---|---|
| `DB_NAME` | `YasinMCQsProDB` | IndexedDB database name |
| `DB_VERSION` | `2` | Database version |
| `STORES.CHUNKS` | `questionChunks` | Cached question chunks |
| `STORES.CUSTOM` | `customQuestions` | User-added/imported questions |
| `STORES.ANSWERS` | `userAnswers` | Answer records |
| `STORES.BOOKMARKS` | `bookmarks` | Bookmark records |
| `STORES.NOTES` | `notes` | Personal notes |
| `STORES.HISTORY` | `quizHistory` | Completed quizzes |
| `STORES.SETTINGS` | `settings` | Study metadata |
| `DATA_URL` | `data/mcqs_bilingual_sequential2.json` | Question source |
| `CHUNK_SIZE` | `2500` | Questions per cached chunk |
| `DATASET_VERSION` | `2` | Cache invalidation version |

### Defaults

| Setting | Default |
|---|---|
| Theme | Light |
| Stats panel | Expanded |
| Daily goal | 20 |
| Questions per page | 20 |
| Quiz preset | 10 |
| Quiz time | No limit |
| Quiz mode | Practice |
| Quiz pool | All questions |

### localStorage keys

`theme`, `statsCollapsed`, `perPage`, `dailyGoal`, `statusFilter`, `langFilter`, `categoryFilter`, `sortOrder`, `currentPage`, `dataset_version`, `userAnswers`, `bookmarks`, `studyStreak`, `bestStreak`, `lastStudyDate`, `dailyActivity`.

---

## 18. Question Data Format

### Minimal format

```json
[
  {
    "id": 1,
    "question": "Your question here?",
    "options": [
      { "text": "Option A", "correct": false },
      { "text": "Option B", "correct": true },
      { "text": "Option C", "correct": false },
      { "text": "Option D", "correct": false }
    ]
  }
]
```

### Optional fields

| Field | Purpose |
|---|---|
| `lang` | `"en"` or `"ur"`; otherwise inferred from the question text |
| `category` | One of the 9 categories; otherwise inferred |
| `sourceNote` | A note shown in the feedback box |
| `isCustom` | Marks a user-added/imported question |

### Notes

- Option text may include labels (`A.`, `اے`, etc.); the app strips them.
- At least one option should have `correct: true` for quiz use.
- Questions without a key still appear in Practice with a warning.
- IDs should be unique for stable pairing and progress tracking.
- Importing assigns new IDs automatically.

---

## 19. Customization

### Theme colors

The app uses CSS custom properties in `:root` and `[data-theme="dark"]`. Change `--accent`, `--bg-app`, `--bg-surface`, etc. to rebrand.

### Branding

- App title in `index.html` `<title>`.
- Header brand text.
- Footer credit.
- Manifest `name` / `short_name`.
- Icons in `assets/icons/`.

### Question bank

- Replace or edit `data/mcqs_bilingual_sequential2.json`.
- Keep the JSON array format.
- Use unique IDs.
- Maintain English/Urdu adjacency for pairing.
- After replacing, click **Reload Source JSON** or bump `DATASET_VERSION`.

### Categories

Edit the `CATEGORIES` array in `index.html` and update the classifier patterns if needed.

### Adding questions

Use **Tools → Add Custom MCQ** for one question, or **Import MCQs JSON** for bulk data.

---

## 20. Performance

### First load

- Downloads ~28.9 MB of JSON.
- Normalizes 41,744 questions.
- Caches in 2,500-question chunks in IndexedDB.
- May take several seconds on slower devices/connections.

### Subsequent loads

- Read chunks from IndexedDB.
- No network needed for the question bank.
- Faster startup.

### Rendering

- 10–100 cards per page.
- Search debounced at 180 ms.
- Charts render only on the Analytics view.
- Flashcards cap at 200 cards.
- Quiz palettes render only the active quiz.

### Historical performance targets (from the original documentation)

| Metric | Original target |
|---|---|
| Load time | < 2 s |
| Mobile score | 95+ |
| Accessibility | 90+ |
| SEO | 85+ |

> These were targets from the earlier, smaller version. With the current 41,744-question bank, first load is dominated by the 28.9 MB JSON download. Subsequent loads are much faster because of IndexedDB caching.

---

## 21. Browser Support

| Browser | Version | Status |
|---|---|---|
| Chrome | 80+ | ✅ Fully supported |
| Firefox | 75+ | ✅ Fully supported |
| Safari | 13+ | ✅ Fully supported |
| Edge | 80+ | ✅ Fully supported |
| Android Chrome | Current | ✅ Recommended |
| iOS Safari | 13+ | ✅ Supported |
| Desktop PWA | Chrome/Edge | ✅ Installable |

**Requirements:** JavaScript, IndexedDB, localStorage, `fetch`, and a secure context (HTTPS/localhost) for the service worker.

---

## 22. Troubleshooting

| Issue | Likely cause | Solution |
|---|---|---|
| Questions not loading | Wrong path / server not running / `file://` | Use a local server, check `DATA_URL`, press Retry |
| Loading forever | 28.9 MB download in progress | Wait; check connection; retry |
| Data not saving | IndexedDB/localStorage blocked | Allow site data; use a normal browser window |
| Theme not working | Old cache | Hard-refresh; clear site cache |
| Progress disappeared | Different browser/device or site data cleared | Restore backup; use the same profile |
| Old app version | Service worker cache | Close/reopen, hard-refresh, update `sw.js` |
| Quiz won’t start | No matching questions with answer keys | Change language/category/pool |
| Can’t change answer | Practice mode locks after answering | Use Try Again |
| Chart empty | No activity in selected period | Choose All Time |
| Accuracy stuck at 0% | No questions answered yet | Answer at least one question; the Sharp Shooter achievement additionally needs 20+ answers |
| Streak reset | Missed a day | Start a new streak |
| Import fails | Invalid JSON/array/items | Validate format; check error toast |
| Backup restore fails | Invalid backup file | Use a file exported by this app |
| Print layout wrong | Browser print settings | Use Print Review / adjust margins |
| Custom question can’t be deleted | No delete UI yet | Add carefully; reset does not remove custom questions |

### Developer checks

- Open DevTools → Console for errors.
- Open Application → IndexedDB → `YasinMCQsProDB`.
- Check Network for the JSON request.
- Check Application → Service Workers for update state.
- Verify `sw.js` revisions after editing `index.html`.

---

## 23. FAQ

**Is the app free?**  
Yes, the app itself is free to use. Check the license and data attribution before redistribution.

**Do I need an account?**  
No. There is no login, password, or sign-up.

**Does my data go to a server?**  
No. Progress stays in your browser/device. Only app files, the question JSON, and optional CDN libraries are downloaded.

**Can I use it offline?**  
Yes, after the first successful load.

**Can I install it on my phone?**  
Yes. Use “Install app” / “Add to Home Screen.”

**Does it work on iPhone?**  
Yes, iOS Safari 13+ supports the app and home-screen installation.

**Can two devices sync?**  
No. Use backup/restore to move progress manually.

**Can multiple people share one device?**  
Yes, but they share one progress profile. Use separate devices or browser profiles for separate profiles.

**How many questions are there?**  
41,744 questions, with 247,459 raw options.

**How many categories?**  
Nine.

**Are all questions bilingual?**  
Most have an English/Urdu pair; pairing is detected by adjacent IDs and language difference. Some questions exist in only one language.

**Why do some questions show “No Answer Key”?**  
The source data lacks a `correct: true` option. They are excluded from quizzes.

**Why can’t I change my answer?**  
Practice mode locks answers to keep accuracy data meaningful. Use Try Again.

**What does Try Again do?**  
It deletes that single answer so you can retry; other progress is untouched.

**What is the difference between Practice and Exam quiz mode?**  
Practice gives instant feedback and locks answers. Exam hides feedback, allows changes, and grades on submit.

**What happens when the quiz timer reaches zero?**  
The quiz auto-submits and shows results.

**What happens if I exit a quiz?**  
That quiz’s answers are discarded; it is not added to history.

**Are practice-page answers saved?**  
Yes, immediately.

**Are quiz answers saved during the quiz?**  
They are written to overall progress when the quiz is finished.

**Does a flashcard “Got It” count as answered?**  
No. It records daily activity/streak but does not mark the question answered in the practice bank.

**Can I search by question number?**  
Yes, type `#123` or `123`.

**Can I search my notes?**  
Yes, notes are included in search.

**Can I print?**  
Yes, use Print Review or the browser print function on practice cards.

**Can I export my progress?**  
Yes: JSON full backup and CSV report.

**Can I import my own questions?**  
Yes, one at a time via the form or in bulk via JSON import.

**Can I delete a custom question?**  
There is currently no UI to delete individual custom/imported questions. Add carefully.

**Does Reset All Progress delete custom questions?**  
No. It clears answers, bookmarks, notes, history, streak, and daily activity.

**Does Reload Source JSON delete my progress?**  
No. It re-fetches the base bank and keeps user data.

**Is my data encrypted?**  
Not by the app. Device/browser security protects it.

**Is there ads or tracking?**  
No.

**Does it need a backend?**  
No.

**Can I host it on GitHub Pages?**  
Yes. HTTPS enables PWA features.

**Why is the first load slow?**  
It downloads ~28.9 MB of questions and builds the local cache.

**Why is the app showing an old version?**  
Service worker cache. Close/reopen, hard-refresh, or update `sw.js`.

**Why are option letters sometimes duplicated?**  
This was fixed in the latest update: source labels are stripped and badges are positional. If you still see it, update to the latest `index.html`.

**Why do some options have extra names?**  
The source dataset sometimes contains author/credit lines; the current normalizer discards them after a complete option set.

**Why do some questions have 5 options?**  
Some source questions legitimately have more than four options, or a correct option was preserved beyond the standard set. The UI supports A–E+.

**Why is a question in the wrong category?**  
Categories are inferred by keywords when not explicitly provided. You can add custom questions with the correct category.

**Can I change the category of an existing question?**  
Not through the UI. Edit the source data or add a corrected custom question.

**Can I translate the whole UI to Urdu?**  
The UI labels are English; question content is bilingual. A full UI localization layer is a future enhancement.

**Does the app collect personal information?**  
No name, email, phone, or location is requested.

**Is it safe for children?**  
The app has no ads, chat, or external user content. Supervision is still recommended for device use.

**Can I use it on a tablet?**  
Yes, the layout is responsive.

**Can I use a keyboard?**  
Yes, shortcuts are available on desktop.

**Can I use dark mode?**  
Yes, the theme toggle persists your choice.

**What is the daily goal range?**  
5 to 500 questions per day.

**How is the streak calculated?**  
Consecutive calendar days with at least one recorded activity; a gap resets it.

**How is study time calculated?**  
Estimated from daily activity seconds plus a small per-answer fallback.

**Why is the CSV missing unanswered questions?**  
CSV exports answered-question records only.

**Can I merge two backups?**  
No. Restore replaces answer/bookmark/note/history collections.

**Can I recover deleted progress?**  
Only from a backup. Without a backup, clearing site data is irreversible.

**Where are the app settings stored?**  
In the browser’s localStorage and IndexedDB.

**Can I move the app to another folder?**  
Yes, but keep the file structure intact and serve it from a web server.

**Can I rename the app?**  
Yes, edit the title, header, manifest, and icons.

**Can I replace the question bank?**  
Yes, replace the JSON and reload the source data.

**Can I add images or audio to questions?**  
Not currently. The data model supports text options only.

**Can I add explanations?**  
Use personal notes per question. There is no separate explanation field in the custom form.

**Does the app support RTL?**  
Yes, Urdu questions and options render right-to-left.

**Does the app support multiple languages beyond English/Urdu?**  
Not currently.

**Is there a teacher/admin dashboard?**  
No. It is a single-user study app.

**Can I share my quiz result?**  
Export the CSV/JSON or print the review.

**Can I reset only wrong answers?**  
Yes: Clear Incorrect Answers in Tools.

**Can I reset only one subject?**  
Not directly. Use filters to practice; reset actions are global or wrong-only.

**Can I bookmark a question from a quiz?**  
Not from the active quiz; bookmark from Practice or Flashcards.

**Can I add notes from a quiz?**  
Not from the active quiz; use Practice.

**Can I flag a question permanently?**  
Flagging is quiz-session-only. Use bookmarks for permanent marking.

**Why does the quiz palette show different colors?**  
It reflects current/answered/correct/incorrect/flagged states depending on mode.

**What does “Clear Choice” do?**  
Removes the selected answer in exam mode so the question becomes unanswered again.

**What does “Skipped” mean in results?**  
A question left unanswered when the quiz was submitted.

**Can I review only flagged questions?**  
Yes, the review filter includes Flagged.

**Can I retake only wrong questions?**  
Yes, Retake Wrong Only.

**Can I print the whole question bank?**  
Not as a single action. Use filters/page size and browser print.

**Does the app work in incognito/private mode?**  
It may work, but data is typically discarded when the private session ends. Use a normal window.

**Does clearing cookies delete progress?**  
Clearing site data/cookies can delete localStorage/IndexedDB. Back up first.

**Why does the app need storage permission?**  
The browser may ask to allow site data; this is required for offline caching and progress.

**Can I use it without installing?**  
Yes, open the URL in a browser.

**Can I use it on a smart TV?**  
A browser-based TV may work, but the layout and keyboard/mouse support vary.

**Does it support touch?**  
Yes, all controls are touch-friendly.

**Does it support screen readers?**  
Basic semantic/ARIA support is present, but full screen-reader auditing is recommended.

**Is the source code open?**  
The repository is on GitHub. Check the license and data attribution before reuse.

**How do I report a bug?**  
Open a GitHub issue with device, browser, steps, expected result, actual result, and a screenshot.

**How do I request a feature?**  
Open a GitHub discussion/issue with the use case.

**Who created the app?**  
Yasin Ullah — Pakistani Developer.

---

## 24. Known Limitations

- No multi-device sync or cloud account.
- One progress profile per browser/device.
- No UI to edit/delete individual custom/imported questions.
- No UI to edit the base question bank.
- No image/audio questions.
- No separate explanation field (use notes).
- UI labels are English; question content is bilingual.
- Category inference is heuristic.
- Study time is an estimate.
- Source dataset contains some malformed/duplicated entries; the normalizer cleans most but not all.
- First load requires downloading ~28.9 MB.
- PWA/service worker requires HTTPS or localhost.
- Chart.js and Workbox are CDN-loaded; first use requires internet.
- Data is not encrypted at rest.
- Restore replaces collections rather than merging them.
- No automatic backup scheduling.
- Some browser/private-mode configurations may restrict storage.

---

## 25. Roadmap

| Status | Item |
|---|---|
| 🔄 Planned | Full Urdu UI localization |
| 🔄 Planned | Custom question edit/delete |
| 🔄 Planned | Cloud sync / multi-device account |
| 💡 Considering | Image/audio questions |
| 💡 Considering | AI-powered weak-area recommendations |
| 💡 Considering | Spaced repetition scheduling |
| 💡 Considering | Teacher/class mode |
| 💡 Considering | Timed flashcards |
| 💡 Considering | More export formats (PDF/Excel) |
| 💡 Considering | Voice-based questions |
| 💡 Considering | Collaborative study features |

### Classic future enhancements (retained)

| Feature | Status |
|---|---|
| 🔊 Voice Questions | 🔄 Planned |
| 🌐 Multi-language Support | 🔄 In Progress |
| 📊 Advanced Analytics | 💡 Considering |
| 🤝 Social Features | 💡 Considering |

---

## 26. Contributing

1. Fork the repository.
2. Create a feature branch.
3. Keep changes consistent with the existing single-file structure.
4. Test practice, quiz, analytics, tools, backup, and print flows.
5. Update documentation (`readme.md`, `FEATURES.md`, `CLIENT-README.md`) when features change.
6. Submit a pull request with a clear description and screenshots.

### Data contributions

- Keep IDs unique.
- Maintain English/Urdu adjacency for pairing.
- Mark exactly one correct option where possible.
- Verify category accuracy.
- Avoid duplicate questions.
- Respect the source data’s license/permissions.

---

## 27. License & Data Attribution

**Code license:** The original documentation states the MIT License. Add a `LICENSE` file to the repository if you distribute the project formally.

**Question content:** The question bank is derived from PakMCQs and translation/rewriting workflows. Before redistributing or commercializing the question content, verify that you have the necessary permission from the original content owners. The code license does not automatically grant rights to third-party question text.

**Third-party libraries:**

- Chart.js (CDN) — chart rendering.
- Workbox (CDN) — service worker/precaching.
- Fonts: system fonts with Arabic/Urdu fallbacks.

**Trademarks:** “PakMCQs” belongs to its respective owner. This project is an independent study tool.

---

## 28. Support & Contact

| Contact | Detail |
|---|---|
| Developer | Yasin Ullah |
| Studio | Bannu Software Solutions |
| WhatsApp | 0336-1593533 |
| Bug reports | GitHub Issues |
| Feature requests | GitHub Discussions |
| General inquiries | Project discussion |

When requesting support, include:

- Device and operating system.
- Browser name/version.
- App version or last update date.
- Steps to reproduce.
- Expected vs actual behavior.
- Screenshot/recording if possible.
- Whether a backup exists.

---

## 29. Acknowledgments

Special thanks to all Pakistani students, teachers, and educators who inspired this project. Built with ❤️ for the Pakistani education community.

تمام پاکستانی طلباء، اساتذہ اور معلمین کا خصوصی شکریہ جنہوں نے اس پروجیکٹ کو متاثر کیا۔ پاکستانی تعلیمی برادری کے لیے ❤️ کے ساتھ بنایا گیا۔

---

## 30. Project Stats & LinkedIn Post

### Project stats

- 🌟 41,744 bilingual questions.
- 📚 9 categories.
- 🧠 Practice, flashcards, quizzes, analytics.
- 📱 Installable PWA.
- 💾 Offline-first local storage.
- 🔐 No login, no tracking, no ads.
- ⚡ IndexedDB chunk caching.
- 🖨️ Print-ready review.
- 🌐 English + Urdu with RTL.

> 🌟 **Star this repository if you find it helpful!** | **اگر یہ مددگار لگے تو اس repository کو star کریں!**

### Original LinkedIn post (retained)

> Historical note: this post is retained from the earlier PakMCQs Pro release. The current version additionally uses Chart.js and Workbox via CDN for charts and PWA caching; core app logic still has no backend/API dependency.

🚀 **Excited to share my latest project: PakMCQs Pro!** | **اپنا جدید ترین پروجیکٹ شیئر کرتے ہوئے خوشی ہو رہی ہے: پاک ایم سی کیوز پرو!**

📚 A comprehensive study platform built specifically for Pakistani students to excel in MCQ-based examinations.

✨ **Key Features:** real-time progress tracking, advanced analytics, multiple quiz modes, smart search and filtering, dark/light theme, offline functionality, responsive design.

🛠️ **Tech Stack:** Vanilla JavaScript (ES6+), advanced CSS3 with custom properties, IndexedDB, Progressive Web App.

🎓 **Impact:** Designed to help thousands of Pakistani students prepare effectively for competitive exams, university admissions, and professional certifications.

💡 **What makes it special?** Built with the Pakistani education system in mind, completely offline-capable, no external API dependencies for core logic, performance-optimized.

🌟 **Key Achievements:** Single-file deployment, fast repeat loads, full PWA compatibility, zero backend dependency.

🔮 **Future Plans:** voice-based questions, multi-language support, advanced AI-powered recommendations, collaborative study features.

\#PakistanTech #EducationTechnology #WebDevelopment #JavaScript #StudentSuccess #PakistaniDevelopers #EdTech #MCQs #StudyApp #ProgressiveWebApp

👨‍💻 **Yasin Ullah | Pakistani Developer**  
🇵🇰 **Proudly building solutions for Pakistan’s future**

**💻 Built with passion, precision, and purpose for the Pakistani student community.**

---

# PART 2 — URDU DOCUMENTATION / اردو دستاویز

## 31. Urdu Documentation / اردو دستاویز

> یہ حصہ مکمل ایپ کی اردو دستاویز ہے۔ آسان اردو رہنمائی کے لیے الگ فائل `CLIENT-README.md` بھی موجود ہے۔
>
> [English Documentation ↑](#part-1--english-documentation)

### اردو فہرست

- 31.1 تعارف
- 31.2 ایپ کی شناخت
- 31.3 یہ ایپ کس کے لیے ہے؟
- 31.4 اہم خصوصیات
- 31.5 اسکرین بہ اسکرین رہنمائی
- 31.6 مکمل ورک فلو
- 31.7 سوالات اور مضامین
- 31.8 دو لسانی جوڑا اور RTL
- 31.9 پیش رفت، اسٹریک اور کامیابیاں
- 31.10 تلاش، فلٹرز، ترتیب
- 31.11 کوئز کے اصول
- 31.12 ڈیٹا اور رازداری
- 31.13 بیک اپ، ریسٹور، امپورٹ، ایکسپورٹ
- 31.14 PWA، آف لائن، انسٹال
- 31.15 کی بورڈ اور رسائی
- 31.16 پروجیکٹ کی ساخت
- 31.17 انسٹالیشن اور ڈیپلائمنٹ
- 31.18 کنفیگریشن
- 31.19 سوالات کا JSON فارمیٹ
- 31.20 کسٹمائزیشن
- 31.21 پرفارمنس
- 31.22 براؤزر سپورٹ
- 31.23 مسائل اور حل
- 31.24 عام سوالات (مختصر)
- 31.25 حدود
- 31.26 روڈمیپ
- 31.27 تعاون
- 31.28 لائسنس اور ڈیٹا
- 31.29 رابطہ
- 31.30 شکریہ
- 31.31 پروجیکٹ کے اعداد و شمار

### 31.1 تعارف

**یاسین ایم سی کیوز پرو** ایک جدید مطالعہ ایپ ہے، جس میں **41,744 دو لسانی سوالات** (انگریزی اور اردو) اور **9 مضامین** ہیں۔ ایپ کو موبائل، ٹیبلٹ یا کمپیوٹر پر کھولا جا سکتا ہے اور اسے ایپ کی طرح انسٹال بھی کیا جا سکتا ہے۔

ایپ کا مکمل مطالعہ چکر یہ ہے:

1. سوال پڑھیں۔
2. جواب دیں۔
3. فوراً صحیح/غلط معلوم کریں۔
4. صحیح جواب دیکھیں۔
5. مشکل سوال محفوظ کریں۔
6. اپنا نوٹ لکھیں۔
7. فلیش کارڈ سے دہرائیں۔
8. ٹائم والا کوئز دیں۔
9. تجزیات سے کمزوری پہچانیں۔
10. اپنی پیش رفت کی محفوظ نقل بنائیں۔

**اہم بات:** ایپ میں لاگ ان، سرور اکاؤنٹ، کلاؤڈ ڈیٹا بیس اور ٹیلی میٹری نہیں ہے۔ ساری پیش رفت صارف کے اپنے آلے میں محفوظ رہتی ہے۔ ایک آلے سے دوسرے آلے پر پیش رفت خود بخود نہیں جاتی؛ اس کے لیے محفوظ نقل (Backup) استعمال کریں۔

### 31.2 ایپ کی شناخت

| چیز | تفصیل |
|---|---|
| ایپ کا نام | YasinMCQs Pro — Advanced Study Platform |
| پرانا نام | PakMCQs Pro |
| بنانے والا | یاسین اللہ — پاکستانی ڈیولپر |
| سوالات کی فائل | `data/mcqs_bilingual_sequential2.json` |
| سوالات | 41,744 |
| خام جوابات | 247,459 |
| مضامین | 9 |
| زبانیں | انگریزی، اردو |
| اسٹوریج | IndexedDB + localStorage |
| بیک اینڈ | کوئی نہیں |
| انسٹال | ہاں (PWA) |
| آف لائن | ہاں، پہلی کامیاب لوڈنگ کے بعد |

### 31.3 یہ ایپ کس کے لیے ہے؟

- سی ایس ایس، پی ایم ایس، ایف پی ایس سی، پی پی ایس سی، این ٹی ایس، ای ٹی ای اے وغیرہ کی تیاری کرنے والے
- یونیورسٹی داخلہ امتحانات (MDCAT، ECAT وغیرہ) کے طلباء
- اسکول، کالج اور اکیڈمی کے طلباء
- اساتذہ
- والدین
- خود مطالعہ کرنے والے
- کوچنگ سینٹر

**صارف کا ماڈل:** یہ ایک مقامی، ایک صارف والی ایپ ہے۔ کوئی سائن اپ، لاگ ان یا الگ ایڈمن/ٹیچر/اسٹوڈنٹ کردار نہیں۔ ایک براؤزر/آلے پر ایک پیش رفت پروفائل ہوتی ہے۔ ایک ہی آلے پر کئی لوگ استعمال کریں تو وہ ایک ہی پروفائل شیئر کریں گے۔

### 31.4 اہم خصوصیات

| حصہ | کام |
|---|---|
| ڈیش بورڈ | کل سوالات، جوابات، درستگی، اسٹریک، روزانہ ہدف |
| مشق | فوری جواب، فلٹرز، تلاش، ترتیب، صفحہ بندی، نوٹ، بک مارک، ترجمہ |
| سوالات | 41,744 دو لسانی سوالات، 9 مضامین، جواب کی نشاندہی، صفائی |
| تلاش | سوال، جوابات، نوٹ، نمبر، `#ID` |
| فلٹرز | حالت، زبان، مضمون، ترتیب، صفحہ سائز، جمپ، ری سیٹ |
| دو لسانی | انگریزی↔اردو جوڑا اور ترجمہ |
| بک مارک | دہرائی کے لیے محفوظ سوالات |
| نوٹ | ہر سوال پر ذاتی نوٹ |
| فلیش کارڈز | جواب چھپا کر یاد کرنے کا طریقہ |
| کوئز بنانا | 10/25/50/100، اپنی گنتی، وقت، پول، موڈ، زبان، مضمون، ترتیب |
| کوئز انجن | ٹائمر، جھنڈا، نیویگیٹر، آگے/پیچھے، صاف انتخاب، خود جمع، کی بورڈ |
| نتیجہ | اسکور، فیصد، صحیح/غلط/چھوڑے، وقت، پیغام |
| جائزہ | سب/غلط/صحیح/چھوڑے/جھنڈا، صرف غلط دوبارہ، پرنٹ |
| تجزیات | وقت کے مطابق KPIs، 7 دن کا چارٹ، مضمون کا چارٹ، جدول، کوئز تاریخ |
| کامیابیاں | 9 نشان |
| اسٹریک/ہدف | لگاتار دن، روزانہ ہدف |
| اپنے سوالات | اپنا MCQ بنانا |
| امپورٹ | JSON فائل سے سوالات شامل کرنا |
| بیک اپ | مکمل JSON محفوظ نقل |
| ریسٹور | محفوظ نقل واپس لگانا |
| ایکسپورٹ | JSON اور CSV |
| ڈیٹا ٹولز | غلط جوابات صاف، سوالات دوبارہ لوڈ، سب ری سیٹ |
| PWA | انسٹال، آف لائن، اپڈیٹ |
| تھیم | دن/رات |
| ریسپانسو | موبائل/ٹیبلٹ/کمپیوٹر |
| RTL | اردو دائیں سے بائیں |
| پرنٹ | سوال کارڈ اور جائزہ |
| کی بورڈ | `/`، `T`، `1–5`، `A–E`، تیر، `F`، `Space`، `Esc` |
| رازداری | کوئی لاگ ان، ٹریکنگ، اشتہار یا کلاؤڈ نہیں |

### 31.5 اسکرین بہ اسکرین رہنمائی

#### 31.5.1 ہیڈر

- برانڈ/لوگو — مشق کے صفحے پر واپس
- کل سوالات کا نشان
- تلاش کا خانہ
- صاف کرنے کا بٹن (×)
- تلاش کا بٹن (/)
- Practice، Flashcards، Quiz، Analytics، Tools
- گنتی چھپانے/دکھانے کا بٹن
- تھیم بدلنے کا بٹن
- New Quiz

#### 31.5.2 ڈیش بورڈ

پانچ کارڈ:

1. Total Bank — کل سوالات
2. Answered — جواب دیے گئے سوالات
3. Accuracy — درستگی
4. Study Streak — لگاتار دن
5. Daily Goal — آج کا ہدف

نیچے اسٹریک کا پیغام اور کامیابی کے نشان۔ ہر عمل کے بعد یہ گنتی خود بخود بدلتی ہے۔

#### 31.5.3 مشق (Practice)

**فلٹرز:** All، Unanswered، Correct، Incorrect، Bookmarked، With Notes۔

**زبان:** All Lang، English، Urdu۔

**مضمون:** All Categories + 9 مضامین، ہر ایک کے ساتھ سوالات کی گنتی۔

**ترتیب:** ID ↑، ID ↓، Unanswered First، Incorrect First، Randomize۔

**صفحہ سائز:** 10، 20، 50، 100۔

**Jump #ID:** سوال نمبر لکھ کر Go۔

**Quiz Incorrect:** صرف غلط جوابات کا کوئز۔

**Reset Filters:** فلٹر واپس، پیش رفت نہیں مٹتی۔

**سوال کارڈ:** نمبر، زبان، مضمون، Custom نشان، صحیح/غلط حالت، No Answer Key انتباہ، ترجمہ/نوٹ/بک مارک بٹن، سوال، ترجمہ باکس، جوابات، فیڈبیک، صحیح جواب، ماخذ نوٹ، نوٹ پیش منظر/ایڈیٹر۔

**جواب دینے کا طریقہ:** جواب پر کلک کریں → جواب محفوظ ہو جاتا ہے → جوابات بند ہو جاتے ہیں → فوراً صحیح/غلط → غلط ہو تو صحیح جواب → Try Again سے صرف وہی جواب مٹتا ہے۔

**خاص حالتیں:**

- جواب کی نشاندہی نہ ہو تو No Answer Key۔
- پہلے جواب دے دیا ہو تو جوابات بند۔
- اپنا سوال ہو تو Custom۔
- زیادہ جوابات ہوں تو نارملائزر صفائی کرتا ہے۔
- لیبل کی تکرار نہیں ہوتی؛ A/B/C/D مقام کے مطابق بنتے ہیں۔

#### 31.5.4 فلیش کارڈز

**پول:** Current Filtered Bank، Bookmarked، Incorrect، Unanswered۔

**زبان:** All/English/Urdu۔

**Shuffle Deck:** ترتیب بدلیں۔

**جواب دیکھیں:** کارڈ پر کلک یا Space۔

**ترجمہ:** Translate۔

**بک مارک:** Bookmark۔

**یاد ہو گیا:** Got It۔

**دوبارہ دیکھنا ہے:** Needs Review۔

**اگلا/پچھلا:** Next/Previous۔

**حد:** زیادہ سے زیادہ 200 کارڈ۔

**اہم:** Got It روزانہ کی سرگرمی اور اسٹریک میں شمار ہوتا ہے، لیکن سوال کو Answered میں شامل نہیں کرتا، اس لیے درستگی نہیں بدلتی۔

#### 31.5.5 کوئز

**سیٹنگ:**

- Preset: 10/25/50/100
- اپنی گنتی: 1–200
- وقت: کوئی نہیں/5/10/20/30/60 منٹ
- سوالات: All/Unanswered/Incorrect/Bookmarked
- موڈ: Practice (فوری فیڈبیک) / Exam (جمع کرنے پر جانچ)
- زبان: All/English/Urdu
- مضمون: All + 9
- Shuffle options: جوابات کی ترتیب بدلنا

**شرط:** صرف وہ سوالات جن کا جواب معلوم ہے کوئز میں آ سکتے ہیں۔

**کوئز کے دوران:** ٹائمر، جھنڈا، نیویگیٹر، آگے/پیچھے، Clear Choice (صرف Exam)، Finish & Grade، Exit (تصدیق کے ساتھ)، پروگریس بار، کی بورڈ۔

**ٹائمر:** 2 منٹ پر انتباہ، 30 سیکنڈ پر خطرہ، صفر پر خود جمع۔

**نتیجہ:** اسکور، فیصد، صحیح/غلط/چھوڑے، وقت، پیغام، Retake Same، Review Wrong، Review All۔

**جائزہ:** All/Incorrect/Correct/Skipped/Flagged، پورا سوال اور جوابات، صحیح جواب نمایاں، غلط انتخاب نمایاں، Retake Wrong Only، Print Review، New Quiz۔

#### 31.5.6 تجزیات

**وقت:** All Time، Last 30 Days، Last 7 Days، Today۔

**کارڈ:** اوسط درستگی، جوابات، بہترین/موجودہ اسٹریک، مطالعہ کا وقت، کوئز، بک مارک/نوٹ۔

**چارٹ:** 7 دن کی سرگرمی، مضمون کی درستگی۔

**جدول:** مضمون کی تفصیل، حالیہ کوئز۔

**کامیابیاں:** 9 نشان، پروگریس بار کے ساتھ۔

**ایکسپورٹ:** JSON (مکمل بیک اپ)، CSV (جوابات کی رپورٹ)۔

#### 31.5.7 ٹولز

- **Add Custom MCQ:** سوال، A–D، صحیح جواب، مضمون، Save۔
- **Daily Goal:** 5–500، Update Goal۔
- **Backup:** Download Full Backup (.json)۔
- **Restore:** Restore Backup (.json)۔
- **Import:** Import MCQs JSON۔
- **Clear Incorrect Answers:** صرف غلط جوابات مٹائیں۔
- **Reload Source JSON:** سوالات دوبارہ لوڈ، پیش رفت محفوظ۔
- **Reset All Progress:** جوابات، بک مارک، نوٹ، تاریخ، اسٹریک، روزانہ سرگرمی مٹائیں؛ اپنے سوالات نہیں مٹتے۔

#### 31.5.8 موڈل، ٹوسٹ، لوڈنگ، اسکرول

- کوئز سیٹنگ، نتیجہ، تصدیق کے موڈل۔
- کامیابی/خرابی/انتباہ/معلومات کے ٹوسٹ۔
- لوڈنگ اوورلے اور Retry۔
- اوپر جانے کا بٹن۔
- خالی حالت کے پیغام۔

#### 31.5.9 پرنٹ

پرنٹ میں ہیڈر، ٹول بار، صفحہ بندی، ٹوسٹ، ایکشن، فوٹر اور KPI چھپ جاتے ہیں۔ سفید پس منظر، کالا متن، کارڈ ٹوٹنے سے بچاؤ۔

#### 31.5.10 فوٹر اور ریسپانسو

فوٹر میں ایپ کا نام، تعارف اور “Created by Yasin Ullah — Pakistani Developer” لکھا ہوتا ہے؛ پرنٹ میں یہ چھپ جاتا ہے۔

**ریسپانسو:** ڈیسک ٹاپ پر 5 KPI کالم اور دو کالم کوئز؛ ٹیبلٹ پر 3 KPI کالم اور ایک کالم کوئز؛ موبائل پر 2 KPI کالم، ہیڈر لپیٹ میں، تلاش/ٹیب پوری چوڑائی، کوئز نیویگیٹر سوال کے نیچے۔

### 31.6 مکمل ورک فلو

#### پہلی بار

1. ایپ کھولیں۔
2. لوڈنگ اوورلے۔
3. `data/mcqs_bilingual_sequential2.json` ڈاؤن لوڈ۔
4. سوالات کی صفائی اور IndexedDB میں 2,500 کے حصوں میں محفوظ۔
5. صارف کی پیش رفت لوڈ۔
6. مضمون کے خانے بھریں۔
7. KPI ڈیش بورڈ۔
8. Practice کھل جائے۔

#### روزانہ مشق

1. Practice کھولیں۔
2. زبان/مضمون چنیں۔
3. Unanswered یا Incorrect چنیں۔
4. جوابات دیں۔
5. فیڈبیک دیکھیں۔
6. غلط دوبارہ کریں۔
7. نوٹ/بک مارک۔
8. ہدف دیکھیں۔

#### فلیش کارڈ دہرائی

1. Flashcards کھولیں۔
2. پول چنیں۔
3. جواب کھولیں۔
4. Needs Review یا Got It۔
5. Shuffle کر کے دہرائیں۔

#### مکمل امتحان

1. Quiz کھولیں۔
2. Full Mock Exam یا اپنی گنتی۔
3. 60 منٹ۔
4. Exam موڈ۔
5. جمع کریں۔
6. غلط کا جائزہ۔
7. صرف غلط دوبارہ۔

#### اپنا سوال

1. Tools کھولیں۔
2. Add Custom MCQ بھریں۔
3. صحیح جواب اور مضمون چنیں۔
4. Save۔
5. سوال فوراً مشق/کوئز/فلیش کارڈ میں۔

#### بیک اپ/ریسٹور

1. Tools کھولیں۔
2. Download Full Backup۔
3. فائل محفوظ رکھیں۔
4. ریسٹور کے لیے فائل چنیں۔
5. UI خود بخود تازہ۔

#### اپڈیٹ

1. فائلیں بدلیں۔
2. `sw.js` اپڈیٹ/بنائیں۔
3. ایپ دوبارہ کھولیں۔
4. پرانی نظر آئے تو hard-refresh یا site cache صاف کریں۔

### 31.7 سوالات اور مضامین

**مضامین:** پاکستان اسٹڈیز، اسلامیات، سائنس اینڈ ٹیک، کمپیوٹر اینڈ آئی ٹی، جغرافیہ، ریاضی، انگریزی گرامر، حالات حاضرہ، عام معلومات۔

**مضمون کی پہچان:** اگر سوال میں مضمون نہ ہو تو ایپ کلیدی الفاظ سے اندازہ لگاتی ہے۔ یہ اندازہ ہمیشہ درست نہیں ہو سکتا؛ اپنے سوال میں مضمون خود چن سکتے ہیں۔

**سوالات کی صفائی:** جدا کرنے والی لکیریں، شور کی لکیریں، A/B/C/D اور اردو لیبل، ٹوٹے ہوئے ٹکڑے، مصنف/کریڈٹ کی لکیریں، جواب کی نشاندہی، مقام کے مطابق حروف، RTL اور non-breaking space۔

**جواب کی نشاندہی:** صرف وہ سوال کوئز میں آتا ہے جس میں کم از کم ایک جواب `correct: true` ہو۔ بغیر نشان والا سوال مشق میں انتباہ کے ساتھ رہتا ہے۔

### 31.8 دو لسانی جوڑا اور RTL

**جوڑا:** ملحقہ IDs (طاق/جفت) اور مختلف زبانیں ہوں تو ترجمہ کا بٹن آتا ہے۔ ترجمہ باکس میں دوسری زبان کا سوال، اور جواب دیا ہو تو صحیح جواب بھی۔

**RTL:** اردو سوال `dir="rtl"`، اردو جوابات کی ترتیب الٹ، ترجمہ باکس دائیں، لمبی سطریں، اردو فونٹ fallback۔

**مخلوط زبان:** سوال کے متن سے بنیادی زبان پہچانی جاتی ہے۔

### 31.9 پیش رفت، اسٹریک اور کامیابیاں

- **Answered:** ایک سوال ایک بار گنتی میں آتا ہے؛ Try Again پر پرانا جواب بدلتا ہے۔
- **Accuracy:** صحیح ÷ جوابات × 100۔
- **Daily Goal:** ڈیفالٹ 20، حد 5–500، بدلنے سے پیش رفت نہیں مٹتی۔
- **Streak:** پہلی سرگرمی 1، اگلے دن بڑھتا ہے، ایک دن سے زیادہ وقفہ پر 0۔
- **Best Streak:** سب سے لمبا ریکارڈ۔
- **کامیابیاں:** پہلا جواب، 25، 100، 500، 1000، 80% (کم از کم 20)، 3 دن، 7 دن، کوئز میں 90%۔
- **مطالعہ کا وقت:** روزانہ سرگرمی سے اندازہ۔

### 31.10 تلاش، فلٹرز، ترتیب

**تلاش:** سوال، جوابات، نوٹ، نمبر، `#ID`۔ 180 ms debounce، Enter، صاف کرنا، فلٹر کے ساتھ مل کر، جوابات نہیں بدلتے۔

**فلٹرز:** حالت، زبان، مضمون، ترتیب، صفحہ سائز، جمپ۔

**محفوظ ترجیحات:** حالت، زبان، مضمون، ترتیب، صفحہ، صفحہ سائز، روزانہ ہدف، تھیم، KPI پینل۔

### 31.11 کوئز کے اصول

- صرف جواب والے سوالات۔
- زبان/مضمون/پول کے مطابق۔
- اتنے سوال نہ ہوں تو کوئز شروع نہیں ہوتا۔
- سوالات بے ترتیب، پہلے N۔
- Practice: فوری فیڈبیک، جواب بند۔
- Exam: فیڈبیک نہیں، جواب بدل سکتے ہیں، Clear Choice۔
- اسکور: صحیح/غلط/چھوڑے، فیصد۔
- ٹائمر: اوپر/نیچے، 2 منٹ انتباہ، 30 سیکنڈ خطرہ، صفر پر جمع۔
- جمع ہونے پر جوابات مجموعی پیش رفت میں، تاریخ میں۔
- Exit پر اس کوئز کے جوابات ضائع۔
- جائزہ read-only، فلٹرز، صرف غلط دوبارہ، پرنٹ، نیا کوئز۔

### 31.12 ڈیٹا اور رازداری

**کہاں محفوظ:**

| ڈیٹا | جگہ |
|---|---|
| سوالات کے حصے | IndexedDB `questionChunks` |
| اپنے سوالات | IndexedDB `customQuestions` |
| جوابات | IndexedDB `userAnswers` + localStorage |
| بک مارک | IndexedDB `bookmarks` + localStorage |
| نوٹ | IndexedDB `notes` |
| کوئز تاریخ | IndexedDB `quizHistory` |
| ترتیبات | IndexedDB `settings` + localStorage |
| تھیم/فلٹر | localStorage |

**ڈیٹابیس:** `YasinMCQsProDB`، ورژن 2، اسٹورز: `questionChunks`، `customQuestions`، `userAnswers`، `bookmarks`، `notes`، `quizHistory`، `settings`۔

**رازداری:** کوئی لاگ ان، سرور، ٹیلی میٹری، اشتہار، مقام یا کلاؤڈ اپ لوڈ نہیں۔ صرف ایپ فائلیں، سوالات کی JSON اور اختیاری CDN لائبریریاں ڈاؤن لوڈ ہوتی ہیں۔ ڈیٹا ایپ کی طرف سے encrypt نہیں ہوتا؛ آلے/براؤزر کی حفاظت ہے۔ سائٹ ڈیٹا صاف کرنے سے پیش رفت مٹ سکتی ہے۔

**حفاظتی مشورے:** آلے کا پاس کوڈ، باقاعدہ بیک اپ، بیک اپ شیئر نہ کریں، مشترکہ آلے پر الگ براؤزر پروفائل، ڈویلپر اسکرپٹس کے API keys rotate کریں۔

### 31.13 بیک اپ، ریسٹور، امپورٹ، ایکسپورٹ

**بیک اپ میں:** settings، dailyActivity، userAnswers، bookmarks، notes، quizHistory، customQuestions۔

**ریسٹور:** جوابات/بک مارک/نوٹ/تاریخ replace، ترتیبات merge، اپنے سوالات کی missing IDs شامل، غلط فائل پر کوئی تبدیلی نہیں۔

**CSV کالم:** QuestionID، Category، Language، Correct، SelectedIndex، AnsweredAt، Note۔ صرف جواب والے سوالات۔

**امپورٹ:** non-empty JSON array، ہر آئٹم میں سوال اور کم از کم دو جواب، غلط آئٹم skip، نئی IDs، custom اسٹور، duplicate detection نہیں، انفرادی delete کا UI نہیں۔

### 31.14 PWA، آف لائن، انسٹال

**اجزاء:** `manifest.json`، `sw.js`، `pwa-register.js`، `offline.html`، `assets/icons/` (8 سائز)۔

**انسٹال:** Android/Chrome مینو → Install app/Add to Home screen؛ iPhone/Safari Share → Add to Home Screen؛ ڈیسک ٹاپ Chrome/Edge ایڈریس بار کا install آئیکن۔

**آف لائن:** پہلی کامیاب لوڈنگ کے بعد ایپ shell اور ڈیٹا cache؛ Chart.js/Workbox CDN سے، cache کے بعد آف لائن؛ پہلی لوڈنگ سے پہلے آف لائن کھولیں تو offline page۔

**اپڈیٹ:** `sw.js` میں revision hashes؛ `index.html` بدلے تو revision بھی؛ build script دوبارہ؛ پرانی نسخہ نظر آئے تو بند/کھولیں یا hard-refresh۔

### 31.15 کی بورڈ اور رسائی

| شارٹ کٹ | کام |
|---|---|
| `/` | تلاش |
| `T` | ترجمہ |
| `1–5` / `A–E` | کوئز جواب |
| `←` / `→` | کوئز آگے/پیچھے |
| `F` | جھنڈا |
| `Space` | فلیش کارڈ جواب |
| `←` / `→` | فلیش کارڈ آگے/پیچھے |
| `Esc` | موڈل بند |

**رسائی:** واضح focus، semantic buttons، ARIA labels، کی بورڈ، RTL، پرنٹ، ریسپانسو متن، ہائی کنٹراسٹ تھیم۔

### 31.16 پروجیکٹ کی ساخت

```
MCQs-App/
├── index.html
├── manifest.json
├── sw.js
├── pwa-register.js
├── offline.html
├── FEATURES.md
├── CLIENT-README.md
├── readme.md
├── assets/icons/
├── data/
│   ├── mcqs_bilingual_sequential2.json
│   ├── mcqs_bilingual.json
│   ├── mcqs_data.json
│   ├── mcqs_urdu.json
│   ├── translated_from_sheets.csv
│   ├── for_translation.csv
│   ├── rewritten_mcqs_and_answers.json
│   ├── rewritten_mcqs_no_ai.json
│   └── pakmcqs_all_questions*.txt
├── scripts/
│   ├── build pwa ... .py
│   ├── converter.py
│   ├── merger.py / merger2.py
│   ├── rewrittenqs.py
│   ├── urrewrittenqs.py
│   ├── rurn.py
│   ├── scrap.py
│   ├── tohtml.py / tohtml2.py
│   ├── toword.py
│   └── listmodel.py
├── archive/
└── docs/
```

**پرانی فائلیں:** اصل دستاویز میں `mcqs_data.json` اور سادہ `assets/` کا ذکر تھا؛ وہ تاریخ اور ڈیٹا پائپ لائن کے لیے موجود ہیں۔ اصل ایپ `data/mcqs_bilingual_sequential2.json` استعمال کرتی ہے۔

#### 31.16.1 ٹیکنالوجی اسٹیک

| ٹیکنالوجی | مقصد |
|---|---|
| HTML5 | ڈھانچہ اور مارک اپ |
| CSS3 custom properties | اسٹائل، ڈارک موڈ، ریسپانسو لے آؤٹ، پرنٹ |
| Vanilla JavaScript (ES6+) | ایپ لاجک، کوئز انجن، اسٹوریج، UI |
| IndexedDB | سوالات کے حصے اور صارف ڈیٹا |
| Web APIs | تلاش، اسٹوریج، فائل ڈاؤن لوڈ، پرنٹ، کی بورڈ، PWA |
| PWA | manifest، service worker، آف لائن، انسٹال |
| Chart.js (CDN) | تجزیات کے چارٹ |
| Workbox (CDN) | service-worker caching |
| localStorage | ترجیحات، اسٹریک، جواب/بک مارک mirror |
| Static JSON | 41,744 سوالات کا bank |

**آرکیٹیکچر:** static single-page ایپ، کوئی بیک اینڈ نہیں۔ براؤزر JSON لاتا ہے، صفائی کرتا ہے، IndexedDB میں محفوظ کرتا ہے، اور ساری اسکرینیں مقامی طور پر بناتا ہے۔

### 31.17 انسٹالیشن اور ڈیپلائمنٹ

**ضروریات:** جدید براؤزر (Chrome 80+، Firefox 75+، Safari 13+، Edge 80+)، JavaScript، مقامی ویب سرور یا اسٹیٹک ہوسٹ، پہلی بار انٹرنیٹ۔

**XAMPP/PHP:**

1. XAMPP انسٹال کریں۔
2. `MCQs-App` فولڈر `htdocs` میں رکھیں۔
3. Apache شروع کریں۔
4. `http://localhost/MCQs-App/` کھولیں۔
5. سوالات لوڈ ہونے کا انتظار کریں۔

**PHP بلٹ اِن سرور:**

```bash
cd MCQs-App
php -S localhost:8080
```

`http://localhost:8080/` کھولیں۔

**GitHub Pages:** repo push، `main` branch سے Pages enable، HTTPS URL کھولیں۔

**سیدھا `index.html`:** تجویز نہیں؛ `file://` پر JSON fetch بلاک ہو سکتا ہے۔

**ڈیپلائمنٹ چیک لسٹ:** تمام فائلیں، سوالات کی JSON، manifest/icons، `sw.js`/`pwa-register.js`، HTTPS/localhost، بغیر console errors، سوالات کی گنتی، تمام صفحات، backup، آف لائن ٹیسٹ۔

### 31.18 کنفیگریشن

| کلید | ویلیو | مقصد |
|---|---|---|
| `DB_NAME` | `YasinMCQsProDB` | IndexedDB نام |
| `DB_VERSION` | `2` | ڈیٹابیس ورژن |
| `CHUNKS` | `questionChunks` | سوالات کے حصے |
| `CUSTOM` | `customQuestions` | اپنے/امپورٹ سوالات |
| `ANSWERS` | `userAnswers` | جوابات |
| `BOOKMARKS` | `bookmarks` | بک مارک |
| `NOTES` | `notes` | نوٹ |
| `HISTORY` | `quizHistory` | کوئز تاریخ |
| `SETTINGS` | `settings` | مطالعہ میٹا |
| `DATA_URL` | `data/mcqs_bilingual_sequential2.json` | سوالات |
| `CHUNK_SIZE` | `2500` | فی حصہ سوالات |
| `DATASET_VERSION` | `2` | cache ورژن |

**ڈیفالٹ:** تھیم light، KPI کھلا، روزانہ ہدف 20، فی صفحہ 20، کوئز preset 10، وقت بغیر حد، موڈ Practice، پول All۔

**localStorage:** `theme`، `statsCollapsed`، `perPage`، `dailyGoal`، `statusFilter`، `langFilter`، `categoryFilter`، `sortOrder`، `currentPage`، `dataset_version`، `userAnswers`، `bookmarks`، `studyStreak`، `bestStreak`، `lastStudyDate`، `dailyActivity`۔

### 31.19 سوالات کا JSON فارمیٹ

```json
[
  {
    "id": 1,
    "question": "یہاں سوال لکھیں؟",
    "options": [
      { "text": "جواب A", "correct": false },
      { "text": "جواب B", "correct": true },
      { "text": "جواب C", "correct": false },
      { "text": "جواب D", "correct": false }
    ]
  }
]
```

**اختیاری:** `lang` (`en`/`ur`)، `category`، `sourceNote`، `isCustom`۔

**نوٹ:** لیبل ہوں تو ایپ صاف کر دیتی ہے؛ کم از کم ایک `correct: true`؛ بغیر جواب والے سوال مشق میں انتباہ کے ساتھ؛ IDs منفرد؛ امپورٹ پر نئی IDs۔

### 31.20 کسٹمائزیشن

- **تھیم:** `:root` اور `[data-theme="dark"]` کے CSS variables بدلیں۔
- **برانڈنگ:** `<title>`، ہیڈر، فوٹر، manifest `name`/`short_name`، آئیکنز۔
- **سوالات:** `data/mcqs_bilingual_sequential2.json` بدلیں، IDs منفرد، انگریزی/اردو جوڑا برقرار، پھر Reload Source JSON یا `DATASET_VERSION` بڑھائیں۔
- **مضامین:** `CATEGORIES` اور classifier patterns۔
- **اپنے سوالات:** Tools → Add Custom MCQ یا Import۔

### 31.21 پرفارمنس

**پہلی لوڈ:** ~28.9 MB JSON، 41,744 سوالات کی صفائی، 2,500 کے حصوں میں IndexedDB، سست آلے/انٹرنیٹ پر کئی سیکنڈ۔

**اگلی لوڈ:** IndexedDB سے، سوالات کے لیے نیٹ ورک نہیں، تیز۔

**رینڈرنگ:** 10–100 کارڈ، 180 ms debounce، چارٹ صرف Analytics پر، فلیش کارڈ 200، کوئز palette صرف فعال کوئز۔

**اصل ہدف (پرانی دستاویز):** لوڈ <2s، موبائل 95+، رسائی 90+، SEO 85+۔ موجودہ 41,744 سوالات کے ساتھ پہلی لوڈ 28.9 MB ڈاؤن لوڈ پر منحصر ہے؛ بعد کی لوڈ تیز۔

### 31.22 براؤزر سپورٹ

| براؤزر | ورژن | حالت |
|---|---|---|
| Chrome | 80+ | ✅ مکمل |
| Firefox | 75+ | ✅ مکمل |
| Safari | 13+ | ✅ مکمل |
| Edge | 80+ | ✅ مکمل |
| Android Chrome | موجودہ | ✅ تجویز کردہ |
| iOS Safari | 13+ | ✅ معاون |
| Desktop PWA | Chrome/Edge | ✅ انسٹال |

**ضروری:** JavaScript، IndexedDB، localStorage، `fetch`، اور service worker کے لیے HTTPS/localhost۔

### 31.23 مسائل اور حل

| مسئلہ | وجہ | حل |
|---|---|---|
| سوالات لوڈ نہیں | غلط path/سرور بند/`file://` | سرور استعمال کریں، `DATA_URL` چیک، Retry |
| ہمیشہ لوڈنگ | 28.9 MB ڈاؤن لوڈ | انتظار، کنکشن، retry |
| ڈیٹا محفوظ نہیں | IndexedDB/localStorage بلاک | سائٹ ڈیٹا کی اجازت، نارمل ونڈو |
| تھیم کام نہیں | پرانا cache | hard-refresh، site cache صاف |
| پیش رفت غائب | دوسرا براؤزر/آلہ یا ڈیٹا صاف | بیک اپ ریسٹور، وہی پروفائل |
| پرانی ایپ | service worker cache | بند/کھولیں، hard-refresh، `sw.js` اپڈیٹ |
| کوئز شروع نہیں | جواب والے سوالات نہیں | زبان/مضمون/پول بدلیں |
| جواب نہیں بدل سکتے | Practice میں جواب بند | Try Again |
| چارٹ خالی | اس مدت میں سرگرمی نہیں | All Time |
| درستگی 0% | ابھی کوئی جواب نہیں | کم از کم ایک جواب دیں؛ 80% والا نشان 20 جواب کے بعد کھلتا ہے |
| اسٹریک 0 | ایک دن چھوٹ | نیا سلسلہ |
| امپورٹ ناکام | غلط JSON/array/items | فارمیٹ چیک، error toast |
| ریسٹور ناکام | غلط بیک اپ | اسی ایپ کا بیک اپ |
| پرنٹ خراب | پرنٹر سیٹنگ | Print Review، margins |
| اپنا سوال delete نہیں | UI نہیں | احتیاط سے شامل کریں؛ reset اپنے سوالات نہیں مٹاتا |

**ڈویلپر چیک:** Console errors، Application → IndexedDB → `YasinMCQsProDB`، Network میں JSON، Application → Service Workers، `sw.js` revisions۔

### 31.24 عام سوالات (مختصر)

- کیا مفت ہے؟ جی ہاں۔
- اکاؤنٹ چاہیے؟ نہیں۔
- ڈیٹا سرور پر جاتا ہے؟ نہیں۔
- آف لائن چلتی ہے؟ پہلی لوڈ کے بعد جی ہاں۔
- موبائل پر انسٹال؟ جی ہاں۔
- iPhone پر؟ جی ہاں، Safari 13+۔
- دو آلے sync؟ نہیں، بیک اپ/ریسٹور۔
- ایک آلے پر کئی لوگ؟ ایک پروفائل۔
- کتنے سوالات؟ 41,744۔
- کتنے مضامین؟ 9۔
- سب دو لسانی؟ زیادہ تر؛ کچھ ایک زبان میں۔
- No Answer Key کیوں؟ ماخذ میں صحیح جواب نہیں۔
- جواب کیوں بند؟ Practice میں درستگی کے لیے۔
- Try Again کیا کرتا ہے؟ صرف وہی جواب مٹاتا ہے۔
- Practice/Exam فرق؟ فوری فیڈبیک بمقابلہ جمع پر جانچ۔
- وقت ختم؟ خود جمع۔
- کوئز چھوڑا؟ جوابات ضائع۔
- مشق کے جواب محفوظ؟ فوراً۔
- کوئز کے جواب؟ جمع ہونے پر۔
- فلیش کارڈ Got It جواب شمار؟ نہیں، صرف سرگرمی/اسٹریک۔
- نمبر سے تلاش؟ `#123` یا `123`۔
- نوٹ تلاش؟ جی ہاں۔
- پرنٹ؟ جی ہاں۔
- ایکسپورٹ؟ JSON/CSV۔
- اپنے سوال؟ جی ہاں۔
- اپنا سوال delete؟ فی الحال UI نہیں۔
- Reset اپنے سوال مٹاتا؟ نہیں۔
- Reload Source JSON پیش رفت مٹاتا؟ نہیں۔
- ڈیٹا encrypt؟ ایپ کی طرف سے نہیں۔
- اشتہار/ٹریکنگ؟ نہیں۔
- بیک اینڈ؟ نہیں۔
- GitHub Pages؟ جی ہاں۔
- پہلی لوڈ سست؟ 28.9 MB۔
- پرانی نسخہ؟ cache؛ بند/کھولیں/hard-refresh۔
- لیبل duplicate؟ تازہ اپڈیٹ میں حل۔
- اضافی نام؟ ماخذ کی noise؛ نارملائزر ہٹاتا ہے۔
- 5 جوابات؟ کچھ سوالات میں زیادہ۔
- غلط مضمون؟ keyword اندازہ؛ اپنے سوال میں صحیح مضمون۔
- پورا UI اردو؟ فی الحال نہیں؛ سوالات دو لسانی۔
- ذاتی معلومات؟ نہیں۔
- بچوں کے لیے محفوظ؟ اشتہار/چیٹ نہیں؛ نگرانی بہتر۔
- ٹیبلٹ؟ جی ہاں۔
- کی بورڈ؟ جی ہاں۔
- ڈارک موڈ؟ جی ہاں۔
- روزانہ ہدف حد؟ 5–500۔
- اسٹریک حساب؟ لگاتار دن؛ وقفہ پر 0۔
- مطالعہ وقت؟ اندازہ۔
- CSV میں بغیر جواب؟ صرف جواب والے۔
- دو بیک اپ merge؟ نہیں۔
- deleted progress recover؟ صرف بیک اپ سے۔
- settings کہاں؟ localStorage/IndexedDB۔
- فولڈر بدل؟ ساخت برقرار، سرور۔
- نام بدل؟ title/header/manifest/icons۔
- سوالات بدل؟ JSON بدل، reload۔
- تصویر/آواز؟ فی الحال نہیں۔
- explanation؟ نوٹ استعمال کریں۔
- RTL؟ جی ہاں۔
- مزید زبانیں؟ فی الحال نہیں۔
- teacher dashboard؟ نہیں۔
- result share؟ CSV/JSON/print۔
- صرف غلط reset؟ Clear Incorrect Answers۔
- صرف ایک مضمون reset؟ نہیں؛ فلٹر سے مشق۔
- کوئز میں بک مارک؟ نہیں؛ Practice/Flashcards سے۔
- کوئز میں نوٹ؟ نہیں؛ Practice سے۔
- مستقل جھنڈا؟ نہیں؛ بک مارک استعمال کریں۔
- palette رنگ؟ حالت کے مطابق۔
- Clear Choice؟ Exam میں انتخاب ہٹانا۔
- Skipped؟ بغیر جواب۔
- صرف جھنڈا جائزہ؟ جی ہاں۔
- صرف غلط دوبارہ؟ جی ہاں۔
- پورا bank پرنٹ؟ فلٹر/page size/browser print۔
- incognito؟ کام کر سکتا ہے، ڈیٹا آخر میں مٹ سکتا ہے۔
- cookies صاف؟ site data سے پیش رفت مٹ سکتی ہے؛ بیک اپ۔
- storage permission؟ offline/progress کے لیے۔
- بغیر انسٹال؟ جی ہاں، URL۔
- سمارٹ ٹی وی؟ براؤزر پر منحصر۔
- ٹچ؟ جی ہاں۔
- screen reader؟ بنیادی ARIA؛ مکمل audit تجویز۔
- سورس open؟ GitHub؛ لائسنس/ڈیٹا شرائط۔
- bug report؟ GitHub issue، تفصیل/اسکرین شاٹ۔
- feature request؟ GitHub discussion/issue۔
- بنانے والا؟ یاسین اللہ۔

### 31.25 حدود

- کثیر آلہ sync/کلاؤڈ اکاؤنٹ نہیں۔
- ایک براؤزر/آلے پر ایک پروفائل۔
- اپنے/امپورٹ سوالات کی edit/delete UI نہیں۔
- بنیادی bank کی edit UI نہیں۔
- تصویر/آواز سوالات نہیں۔
- الگ explanation فیلڈ نہیں (نوٹ استعمال کریں)۔
- UI لیبل انگریزی؛ سوالات دو لسانی۔
- مضمون کا اندازہ heuristic۔
- مطالعہ وقت اندازہ۔
- ماخذ میں کچھ خراب/duplicate اندراجات؛ نارملائزر زیادہ تر صاف کرتا ہے۔
- پہلی لوڈ ~28.9 MB۔
- PWA کے لیے HTTPS/localhost۔
- Chart.js/Workbox CDN؛ پہلی بار انٹرنیٹ۔
- ڈیٹا encrypt نہیں۔
- ریسٹور replace کرتا ہے، merge نہیں۔
- خودکار بیک اپ شیڈول نہیں۔
- کچھ براؤزر/private mode اسٹوریج محدود۔

### 31.26 روڈمیپ

| حالت | چیز |
|---|---|
| 🔄 منصوبہ | مکمل اردو UI |
| 🔄 منصوبہ | اپنے سوالات edit/delete |
| 🔄 منصوبہ | کلاؤڈ sync/اکاؤنٹ |
| 💡 زیر غور | تصویر/آواز سوالات |
| 💡 زیر غور | AI کمزوری کی تجاویز |
| 💡 زیر غور | spaced repetition |
| 💡 زیر غور | teacher/class موڈ |
| 💡 زیر غور | ٹائم والے فلیش کارڈ |
| 💡 زیر غور | PDF/Excel ایکسپورٹ |
| 💡 زیر غور | آواز والے سوالات |
| 💡 زیر غور | باہمی مطالعہ |

### 31.27 تعاون

1. Fork۔
2. Feature branch۔
3. موجودہ single-file ساخت کے مطابق۔
4. Practice/Quiz/Analytics/Tools/Backup/Print ٹیسٹ۔
5. دستاویزات (`readme.md`، `FEATURES.md`، `CLIENT-README.md`) اپڈیٹ۔
6. Pull request، تفصیل/اسکرین شاٹ۔

**ڈیٹا تعاون:** منفرد IDs، انگریزی/اردو جوڑا، ایک صحیح جواب، درست مضمون، duplicate سے بچیں، ماخذ کی اجازت۔

### 31.28 لائسنس اور ڈیٹا

**کوڈ:** اصل دستاویز کے مطابق MIT۔ رسمی تقسیم کے لیے `LICENSE` فائل شامل کریں۔

**سوالات:** PakMCQs اور ترجمہ/rewrite ورک فلو سے ماخوذ۔ تقسیم/تجارت سے پہلے اصل مواد کے حقوق کی اجازت چیک کریں۔ کوڈ لائسنس خودبخود تیسرے فریق کے سوالات کے حقوق نہیں دیتا۔

**لائبریریاں:** Chart.js (CDN)، Workbox (CDN)، سسٹم فونٹس۔

**ٹریڈ مارک:** “PakMCQs” اپنے مالک کی ملکیت؛ یہ ایک آزاد مطالعہ ایپ ہے۔

### 31.29 رابطہ

| رابطہ | تفصیل |
|---|---|
| ڈیولپر | یاسین اللہ |
| اسٹوڈیو | بنوں سافٹ ویئر سلوشنز |
| واٹس اپ | 0336-1593533 |
| بگ رپورٹ | GitHub Issues |
| فیچر درخواست | GitHub Discussions |
| عمومی استفسار | Project discussion |

**مدد مانگتے وقت:** آلہ/OS، براؤزر/ورژن، ایپ ورژن/آخری اپڈیٹ، مراحل، متوقع/اصل نتیجہ، اسکرین شاٹ، بیک اپ موجود ہے یا نہیں۔

### 31.30 شکریہ

تمام پاکستانی طلباء، اساتذہ اور معلمین کا خصوصی شکریہ جنہوں نے اس پروجیکٹ کو متاثر کیا۔ پاکستانی تعلیمی برادری کے لیے ❤️ کے ساتھ بنایا گیا۔

### 31.31 پروجیکٹ کے اعداد و شمار

- 41,744 دو لسانی سوالات
- 9 مضامین
- مشق، فلیش کارڈ، کوئز، تجزیات
- انسٹال کے قابل PWA
- آف لائن مقامی اسٹوریج
- کوئی لاگ ان/ٹریکنگ/اشتہار نہیں
- IndexedDB chunk caching
- پرنٹ کے قابل جائزہ
- انگریزی + اردو RTL

---

## 32. Appendices

### Appendix A — Screen & Element Map

| Screen | Main elements |
|---|---|
| Global header | brand, count, search, clear, search button, nav tabs, collapse, theme, New Quiz |
| KPI panel | 5 cards, 2 progress bars, streak banner, inline badges |
| Practice | status filter, language filter, category, sort, per-page, jump, Quiz Incorrect, Reset, results bar, cards, pagination |
| Flashcards | pool, language, shuffle, counter, card, translate, bookmark, review, got it, prev/next |
| Quiz | config modal, timer, flag, submit, exit, progress, question, options, prev/next, clear, final submit, palette |
| Quiz results | score, percentage, message, correct/incorrect/skipped/time, retake/review buttons |
| Quiz review | summary, filters, cards, retake wrong, print, new quiz |
| Analytics | time filter, exports, 5 KPI cards, 2 charts, category table, history table, achievements |
| Tools | custom MCQ form, daily goal, backup, restore, import, clear wrong, reload source, reset |
| Modals | quiz config, quiz result, confirmation |
| Feedback | loading overlay, toasts, empty states, scroll-to-top |

### Appendix B — Local Data Keys

**IndexedDB:** `YasinMCQsProDB` → `questionChunks`, `customQuestions`, `userAnswers`, `bookmarks`, `notes`, `quizHistory`, `settings`.

**localStorage:** `theme`, `statsCollapsed`, `perPage`, `dailyGoal`, `statusFilter`, `langFilter`, `categoryFilter`, `sortOrder`, `currentPage`, `dataset_version`, `userAnswers`, `bookmarks`, `studyStreak`, `bestStreak`, `lastStudyDate`, `dailyActivity`.

### Appendix C — Sample Bilingual Pair

```json
[
  {
    "id": 13,
    "question": "Who is the current IG of New Railways Police?",
    "options": [
      { "text": "A. Muhammad Tahir Rai", "correct": true },
      { "text": "B. Inam Ghani", "correct": false },
      { "text": "C. Rao Sardar Ali Khan", "correct": false },
      { "text": "D. None of these", "correct": false }
    ]
  },
  {
    "id": 14,
    "question": "نیو ریلوے پولیس کا موجودہ آئی جی کون ہے؟",
    "options": [
      { "text": "اے محمد طاہر رائے", "correct": true },
      { "text": "بی انعام غنی", "correct": false },
      { "text": "سی راؤ سردار علی خان", "correct": false },
      { "text": "D. ان میں سے کوئی نہیں۔", "correct": false }
    ]
  }
]
```

The app strips the leading `A.`/`اے`/`بی`/`سی`/`D.` labels and displays clean option text with positional A/B/C/D badges.

### Appendix D — Recent Updates Documented

| Update | Detail |
|---|---|
| **Option label cleanup** | Strips Latin and Urdu labels (`A.`, `B)`, `اے`, `بی`, `سی`, `ڈی`, `ج`, `ب`, `د`, etc.) from option text. |
| **Safe Urdu parsing** | Requires a separator after a label, so words like `سندھ` and `بہاولپور` are not truncated. |
| **Positional option letters** | A/B/C/D badges always match the option slot, even if the source label is wrong or missing. |
| **Stray noise removal** | Author/credit names after a complete option set no longer merge into the last option. |
| **Unlabeled option sets** | Questions with no lettered options stay as separate choices instead of collapsing into one string. |
| **Non-breaking spaces** | Handles `\u00A0` and Urdu punctuation (`۔`). |
| **Custom question storage** | Options are stored cleanly; no letter prefix is baked into new custom questions. |
| **Answer-key preservation** | A correct option beyond the standard four is still preserved. |
| **Service worker revision** | `sw.js` revision updated so the PWA cache refreshes after the fix. |
| **Documentation** | This README, `FEATURES.md`, and `CLIENT-README.md` fully updated. |

---

<div align="center">

**YasinMCQs Pro**  
**Created with 💝 by Yasin Ullah — Pakistani Developer**  
📱 WhatsApp: **0336-1593533**

*Built with passion, precision, and purpose for the Pakistani student community.*

</div>
