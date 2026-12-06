# 🎓 YasinMCQs Pro — Comprehensive Feature, Functionality & Module Report

> **App:** YasinMCQs Pro — Advanced Bilingual Study Platform  
> **Also documented as:** PakMCQs Pro (legacy name)  
> **Type:** Offline-first, installable, single-page web application  
> **Question bank:** 41,744 bilingual MCQs (English + Urdu)  
> **Categories:** 9  
> **Created by:** Yasin Ullah — Pakistani Developer  
> **Report purpose:** Complete client-facing and technical feature audit of every module, screen, workflow, and capability in the application.

---

## 📊 Application Snapshot

| Item | Detail |
|---|---|
| **Application name** | YasinMCQs Pro — Advanced Study Platform |
| **Legacy name** | PakMCQs Pro |
| **Platform** | Modern web browser (desktop, tablet, mobile) + installable app (PWA) |
| **Question count** | 41,744 questions |
| **Raw option count** | 247,459 options |
| **Question languages** | English and Urdu |
| **Categories** | Pakistan Studies, Islamic Studies, Science & Tech, Computer & IT, Geography, Mathematics, English & Grammar, Current Affairs, General Knowledge |
| **User model** | Single local learner profile — no login, no server account |
| **Data location** | The user’s own browser/device storage |
| **Internet requirement** | Only for the first load / update; afterwards works offline |
| **Backend requirement** | None |
| **Main data file** | `data/mcqs_bilingual_sequential2.json` (about 28.9 MB) |
| **Storage engine** | IndexedDB with `localStorage` preference fallback |
| **Architecture** | Single-file HTML/CSS/JavaScript application + static assets |
| **Distribution** | Static hosting, XAMPP/PHP local server, GitHub Pages, or any web server |

---

## 🧩 Master Feature Matrix

| 📋 Module & Features | ✨ Key Capabilities | 🔐 Access, Safety & Data Behavior |
|---|---|---|
| **🏠 Dashboard & KPI Strip**<br>✅ Total Bank counter<br>✅ Answered counter<br>✅ Accuracy percentage<br>✅ Study streak<br>✅ Daily goal progress<br>✅ Language split (EN/UR)<br>✅ Correct/wrong split<br>✅ Best streak<br>✅ Collapsible statistics panel | 📊 Instant snapshot of the learner’s whole journey<br>📈 Visual progress bars<br>🔥 Streak motivation banner<br>🏅 Inline achievement badges<br>📱 Responsive 5-card grid<br>⚡ Updates immediately after every action | 🔐 Visible only on the user’s own device<br>👁️ No account or role restriction<br>🔄 Auto-refreshes after answers, quizzes, and goal changes<br>💾 Preferences saved locally |
| **📚 Question Bank**<br>✅ 41,744 bilingual questions<br>✅ 9 subject categories<br>✅ Automatic category classification<br>✅ Odd/even bilingual pairing<br>✅ Answer-key detection<br>✅ Malformed-option cleanup<br>✅ Label stripping (A/B/C/D and Urdu labels)<br>✅ Source-noise filtering<br>✅ Custom question support | 🧠 One large bank for many exam types<br>🔗 English↔Urdu translation pairing<br>🧹 Clean option text without duplicated letters<br>🛡️ Questions without answer keys are flagged, not hidden<br>➕ User can add/import more questions | 🔐 Read-only base bank; user changes never modify the original JSON<br>💾 IndexedDB chunk cache (2,500 questions per chunk)<br>🔄 “Reload Source JSON” re-fetches without deleting progress<br>📝 Custom questions stored separately |
| **🔍 Global Search**<br>✅ Search question text<br>✅ Search all option text<br>✅ Search personal notes<br>✅ Numeric ID search<br>✅ `#ID` search<br>✅ 180 ms debounce<br>✅ Clear button<br>✅ `/` keyboard shortcut | 🔎 Find any question instantly<br>🎯 Jump straight to a known question number<br>📝 Find saved notes by keyword<br>⚡ Fast filtering on 41k+ records<br>⌨️ Keyboard-first workflow | 🔐 Search runs locally; no query leaves the device<br>👁️ Search respects active language/category/status filters<br>💾 Last filter state restored on reload |
| **🎛️ Practice Filters & Sorting**<br>✅ All / Unanswered / Correct / Incorrect<br>✅ Bookmarked / With Notes<br>✅ All / English / Urdu language filter<br>✅ 9 category filters with counts<br>✅ ID ascending / descending<br>✅ Unanswered first<br>✅ Incorrect first<br>✅ Random order<br>✅ 10/20/50/100 per page<br>✅ Jump to question ID<br>✅ Reset filters | 🎯 Study exactly the slice you need<br>🔁 Prioritize weak or unseen questions<br>📄 Control page size for speed or depth<br>🎲 Randomize to avoid memorizing order<br>🧭 Jump directly to any question | 🔐 Filters are personal and device-local<br>💾 Status/language/category/sort/page persisted<br>🧹 “Reset Filters” never deletes answers<br>👁️ Search + filters combine predictably |
| **📝 Practice Question Cards**<br>✅ Question number badge<br>✅ Language badge<br>✅ Category badge<br>✅ Custom badge<br>✅ Correct/Incorrect status<br>✅ “No Answer Key” warning<br>✅ A/B/C/D option badges<br>✅ Instant answer feedback<br>✅ Correct-option reveal<br>✅ Source note display<br>✅ Try Again<br>✅ Pagination | 📖 Clean, exam-style reading layout<br>🌐 RTL support for Urdu<br>✅ Immediate learning loop<br>🔁 Retry after a wrong answer<br>🖨️ Print-friendly cards<br>📚 20 cards per page by default | 🔐 Answer locks after selection to protect accuracy data<br>🔄 “Try Again” removes only that answer<br>💾 Every answer stored with timestamp<br>📊 Feeds KPIs, analytics, streaks, achievements |
| **🌐 Bilingual Pairing & Translation**<br>✅ English↔Urdu pair detection<br>✅ Translation toggle per card<br>✅ Pair ID display<br>✅ Paired question text<br>✅ Correct answer shown in translation when available<br>✅ RTL/LTR switching<br>✅ Flashcards translation toggle<br>✅ `T` keyboard shortcut | 🧠 Understand the same concept in both languages<br>🇵🇰 Ideal for Urdu-medium and English-medium learners<br>🔁 Reinforce vocabulary and meaning<br>📱 Works on every screen size | 🔐 Pairing is read-only and derived from question IDs<br>👁️ Translation button only appears when a genuine pair exists<br>💾 Expanded state is temporary per session |
| **🔖 Bookmarks**<br>✅ Bookmark/unbookmark any question<br>✅ Filled bookmark icon state<br>✅ Bookmarked filter<br>✅ Bookmarked quiz pool<br>✅ Bookmarked flashcard pool<br>✅ “Needs Review” adds bookmark<br>✅ Local mirror backup | ⭐ Build a personal revision list<br>🎯 Create a focused quiz from saved items<br>🃏 Study saved items as flashcards<br>📌 Never lose a difficult question | 🔐 Bookmark data stored locally only<br>💾 IndexedDB + localStorage mirror<br>🧹 Removed only by user action or full reset<br>📤 Included in full backup |
| **📓 Personal Study Notes**<br>✅ Per-question note editor<br>✅ Save / cancel / delete<br>✅ Note preview on card<br>✅ “With Notes” filter<br>✅ Notes included in search<br>✅ Notes included in backup<br>✅ Notes included in CSV report<br>✅ Keyboard-friendly textarea | 🧠 Add mnemonics, explanations, references<br>🔎 Search notes by keyword<br>📚 Build a personal knowledge layer<br>📝 View notes while revising | 🔐 Notes are private to the device<br>💾 Stored in IndexedDB + backup<br>🗑️ Deleted only by the user<br>⚠️ “Reset All Progress” removes all notes |
| **🃏 Flashcards**<br>✅ Current filtered bank deck<br>✅ Bookmarked deck<br>✅ Incorrect deck<br>✅ Unanswered deck<br>✅ All/English/Urdu deck filter<br>✅ Shuffle deck<br>✅ Click/space to reveal answer<br>✅ Translation toggle<br>✅ Bookmark button<br>✅ Needs Review<br>✅ Got It<br>✅ Previous/Next<br>✅ Deck capped at 200 cards | 🎴 Active recall study mode<br>🔁 Spaced-repetition-style review loop<br>🌐 Bilingual card support<br>⭐ One-tap bookmarking<br>📈 “Got It” records study activity<br>⌨️ Space/arrow keyboard support | 🔐 Deck built only from locally loaded questions<br>👁️ Only questions with answer keys appear<br>💾 “Needs Review” writes a bookmark<br>📊 “Got It” updates daily activity/streak, not the answered bank count |
| **🎮 Quiz Configuration**<br>✅ Quick Practice preset (10)<br>✅ Standard Quiz preset (25)<br>✅ Comprehensive preset (50)<br>✅ Full Mock Exam preset (100)<br>✅ Custom count 1–200<br>✅ No time limit / 5 / 10 / 20 / 30 / 60 minutes<br>✅ All / Unanswered / Incorrect / Bookmarked pool<br>✅ Practice mode (instant feedback)<br>✅ Exam mode (graded on submit)<br>✅ All/English/Urdu language<br>✅ Category filter<br>✅ Shuffle option order | ⚙️ Fully configurable test experience<br>📝 Simulate real exam conditions<br>🎯 Target weak areas or saved items<br>🔀 Reduce answer-position memorization<br>⏱️ Practice time management | 🔐 Only questions with answer keys are eligible<br>👁️ Quiz pool is independent of practice filters<br>💾 Configuration is session-only<br>⚠️ Starting a new quiz replaces the active quiz |
| **⏱️ Quiz Engine**<br>✅ One active quiz session<br>✅ Question navigator palette<br>✅ Current/answered/flagged states<br>✅ Progress bar<br>✅ Count-up or countdown timer<br>✅ Warning at 2 minutes<br>✅ Critical at 30 seconds<br>✅ Auto-submit at zero<br>✅ Flag/unflag question<br>✅ Previous/Next navigation<br>✅ Clear choice (exam mode)<br>✅ Unanswered-submit confirmation<br>✅ Keyboard 1–5 / A–E<br>✅ Arrow navigation<br>✅ `F` flag shortcut<br>✅ Exit confirmation | 🧭 Full exam-like control<br>🚩 Mark uncertain questions<br>⏰ Never overrun the time limit<br>📊 See answered count live<br>📱 Mobile-friendly palette<br>🔄 Practice mode locks after feedback | 🔐 Practice answers lock immediately<br>👁️ Exam answers stay editable until submit<br>💾 Answers are written to overall progress only on finish<br>⚠️ Exiting mid-quiz discards that quiz’s answers |
| **🏁 Quiz Results**<br>✅ Score correct/total<br>✅ Percentage<br>✅ Correct count<br>✅ Incorrect count<br>✅ Skipped count<br>✅ Total time<br>✅ Performance message<br>✅ Retake Same<br>✅ Review Wrong<br>✅ Review All | 🎯 Clear outcome summary<br>📈 Instant percentage<br>🔁 Retake the exact same set<br>🧐 Jump into targeted review<br>🎉 Motivational feedback tiers | 🔐 Results stored in quiz history on finish<br>💾 All answered questions also stored individually<br>📊 Feeds best-quiz achievement and analytics<br>🧹 History removed only by reset |
| **🔎 Quiz Review**<br>✅ All / Incorrect / Correct / Skipped / Flagged filters<br>✅ Full question and options<br>✅ Correct answer highlighted<br>✅ User’s wrong choice highlighted<br>✅ Retake Wrong Only<br>✅ Print Review<br>✅ New Quiz from review<br>✅ Flagged badge | 📖 Learn from every mistake<br>🎯 Focus only on missed items<br>🖨️ Printable review sheet<br>🔁 Convert mistakes into a new quiz<br>📌 Revisit flagged items | 🔐 Review is read-only<br>👁️ Filter counts come from the finished quiz<br>💾 Review does not alter stored answers<br>🖨️ Print layout hides navigation chrome |
| **📈 Analytics Dashboard**<br>✅ All time / 30 / 7 / 1 day filter<br>✅ Average accuracy<br>✅ Correct total<br>✅ Answered total<br>✅ Best streak<br>✅ Current streak<br>✅ Study time estimate<br>✅ Quizzes completed<br>✅ Bookmarks + notes count<br>✅ 7-day activity chart<br>✅ Category accuracy chart<br>✅ Category breakdown table<br>✅ Recent quiz history table<br>✅ Export JSON<br>✅ Export CSV | 📊 See the full learning picture<br>📅 Compare time periods<br>📚 Identify weak categories<br>🏆 Track quiz performance over time<br>📤 Share/archive progress reports<br>📉 Spot declining accuracy early | 🔐 Analytics are personal and local<br>👁️ Reports respect selected time range<br>💾 History retained until reset<br>📤 Exports are generated on-device |
| **🏅 Achievements & Gamification**<br>✅ 9 achievements<br>✅ First Step (1 answer)<br>✅ Warm Up (25)<br>✅ Century Club (100)<br>✅ Dedicated Scholar (500)<br>✅ Grand Master (1,000)<br>✅ Sharp Shooter (80%+, min 20)<br>✅ Consistent (3-day streak)<br>✅ Unstoppable (7-day streak)<br>✅ Quiz Champion (90%+ quiz)<br>✅ Progress bars per achievement<br>✅ Inline top badges | 🎯 Motivation through milestones<br>📈 Visible progress toward each goal<br>🔥 Encourages daily consistency<br>🏆 Rewards accuracy, volume, and streaks<br>📱 Compact dashboard badges | 🔐 Achievement state computed from local progress<br>👁️ No manual unlock or cheating UI<br>💾 Survives reloads until progress reset<br>📊 Accuracy badge requires minimum sample size |
| **🔥 Study Streak & Daily Goal**<br>✅ Consecutive-day streak<br>✅ Best streak record<br>✅ Automatic reset after a missed day<br>✅ Daily answered counter<br>✅ Configurable daily goal (5–500)<br>✅ Daily progress bar<br>✅ Daily activity calendar data<br>✅ Streak banner message | 📅 Build a study habit<br>🎯 Set a realistic daily target<br>📈 Track consistency over weeks<br>🔥 “Don’t break the chain” motivation<br>📊 Feeds analytics and achievements | 🔐 Stored locally with date keys<br>💾 Recomputed on load for missed days<br>⚠️ Changing the goal does not reset progress<br>🧹 Reset All Progress clears streak and activity |
| **➕ Custom MCQ Builder**<br>✅ Question text field<br>✅ Options A–D<br>✅ Correct option selector<br>✅ 9 category selector<br>✅ Validation (question + 2 options + valid key)<br>✅ Auto ID assignment<br>✅ Saves to custom bank<br>✅ Included in practice/quiz/search<br>✅ Included in backup | ✍️ Add your own questions in seconds<br>🏫 Adapt the app to a specific syllabus<br>➕ Combine official and custom content<br>🔎 Custom questions behave like normal questions<br>📤 Backup preserves them | 🔐 Stored locally as custom records<br>💾 IndexedDB custom store<br>🛡️ Invalid submissions rejected with toast<br>⚠️ No edit/delete UI for custom questions yet |
| **📥 Import MCQs**<br>✅ Import JSON array file<br>✅ Validates array/non-empty<br>✅ Requires question + 2 options<br>✅ Auto-assigns new IDs<br>✅ Marks records as custom<br>✅ Skips malformed items<br>✅ Refreshes category counts and KPIs<br>✅ Imported items persist | 📦 Bulk-add a school’s question set<br>🚀 Avoid manual one-by-one entry<br>🧩 Extend the bank without rebuilding<br>💾 Stored with custom questions<br>📊 Instantly available in all modes | 🔐 File parsed entirely on-device<br>🛡️ Invalid JSON shows an error toast<br>👁️ No duplicate detection — IDs are always new<br>⚠️ No bulk-delete UI after import |
| **💾 Full Backup**<br>✅ One-click JSON backup<br>✅ Settings included<br>✅ Daily activity included<br>✅ Answers included<br>✅ Bookmarks included<br>✅ Notes included<br>✅ Quiz history included<br>✅ Custom questions included<br>✅ Dated filename | 🛡️ Protect against device/browser data loss<br>📦 Move progress to another device<br>🗄️ Keep periodic archives<br>📤 Share a complete profile snapshot<br>🔄 Restore later | 🔐 File is created locally<br>⚠️ Backup contains personal notes/progress — store safely<br>💾 No cloud upload<br>📅 Recommended before resets/updates |
| **♻️ Restore Backup**<br>✅ JSON file picker<br>✅ Restores answers<br>✅ Restores bookmarks<br>✅ Restores notes<br>✅ Restores quiz history<br>✅ Restores daily activity<br>✅ Merges settings<br>✅ Adds missing custom questions<br>✅ Refreshes all UI | 🔄 Recover after clearing browser data<br>📱 Move to a new phone/computer<br>🧪 Restore a known-good profile<br>🧩 Bring back custom questions<br>📊 Rebuild analytics instantly | 🔐 Parsing is local<br>⚠️ Restore replaces existing answers/bookmarks/notes/history<br>🛡️ Invalid JSON shows an error; valid backups restore contained collections<br>🧩 Existing custom IDs are not duplicated |
| **📤 Data Export**<br>✅ Analytics JSON export<br>✅ CSV progress report<br>✅ CSV columns: QuestionID, Category, Language, Correct, SelectedIndex, AnsweredAt, Note<br>✅ Date-stamped filenames<br>✅ Excel-friendly CSV | 📊 Open reports in Excel/Sheets<br>🧾 Archive performance evidence<br>👨‍🏫 Share progress with a teacher/parent<br>📈 Build external charts<br>🗂️ Keep offline records | 🔐 Generated on-device<br>👁️ CSV contains answered questions only<br>📝 Notes are included in CSV<br>⚠️ Treat exports as personal data |
| **🧹 Data Maintenance Tools**<br>✅ Clear Incorrect Answers<br>✅ Reload Source JSON<br>✅ Reset All Progress<br>✅ Confirmation dialog for each<br>✅ Progress-preserving reload<br>✅ Scope-limited reset | 🛠️ Re-practice mistakes as unanswered<br>🔄 Refresh the base bank after data updates<br>🧼 Start over without reinstalling<br>🛡️ Accidental taps prevented<br>📊 UI refreshed after each action | 🔐 Destructive actions require confirmation<br>💾 Reload keeps answers/bookmarks/notes/custom questions<br>🧹 Reset clears answers/bookmarks/notes/history/streak/activity<br>⚠️ Reset does **not** delete custom questions |
| **📱 PWA & Offline Mode**<br>✅ Web app manifest<br>✅ 8 icon sizes (72–512)<br>✅ Service worker (Workbox)<br>✅ Precache of app files<br>✅ Stale-while-revalidate for scripts/styles<br>✅ Cache-first images<br>✅ Offline fallback page<br>✅ Install to home screen<br>✅ Standalone display<br>✅ Portrait orientation | 📲 App-like experience without an app store<br>✈️ Study without internet after first load<br>⚡ Faster repeat visits<br>🔄 Automatic update flow<br>🏠 Home-screen icon<br>📴 Offline-safe progress | 🔐 Service worker requires HTTPS or localhost<br>💾 Cache stored by the browser<br>⚠️ Clearing site data removes cache and progress<br>🔁 Update may require a reload |
| **🎨 Theme & Responsive UI**<br>✅ Light theme<br>✅ Dark theme<br>✅ Theme persistence<br>✅ Chart recoloring in dark mode<br>✅ Collapsible KPI panel<br>✅ Mobile-first layouts<br>✅ Tablet breakpoints<br>✅ Print stylesheet<br>✅ Scroll-to-top button<br>✅ Footer branding/credit<br>✅ Toast notifications<br>✅ Modal dialogs | 🌙 Comfortable night study<br>📱 Works on phones/tablets/desktops<br>🧼 Clean, distraction-free design<br>⚡ Instant visual feedback<br>🖨️ Printable question/review pages<br>♿ Focus-visible outlines | 🔐 Theme stored locally<br>👁️ No account needed<br>💾 Preference survives reload<br>📱 Touch-friendly controls |
| **🌍 RTL & Bilingual Accessibility**<br>✅ Urdu RTL question text<br>✅ RTL option layout<br>✅ RTL translation boxes<br>✅ Larger Urdu line-height<br>✅ Mixed English/Urdu content<br>✅ Language badges<br>✅ Language filters<br>✅ Font stack with Arabic/Urdu fallbacks | 🇵🇰 Natural Urdu reading experience<br>📖 Comfortable line spacing<br>🔀 Seamless mixed-language study<br>🎯 Per-language study sessions<br>📱 Mobile-friendly RTL | 🔐 No special permissions<br>👁️ Content direction derived per question<br>💾 Language filter persisted |
| **⌨️ Keyboard Shortcuts**<br>✅ `/` focus search<br>✅ `T` translate focused card<br>✅ `1–5` / `A–E` select quiz option<br>✅ `←` / `→` navigate quiz<br>✅ `F` flag quiz question<br>✅ `Space` reveal flashcard<br>✅ `←` / `→` move flashcard<br>✅ `Esc` close modals | ⚡ Fast power-user workflow<br>🖥️ Desktop efficiency<br>🎯 Fewer mouse trips<br>📱 Optional on touch devices<br>🧠 Consistent across modules | 🔐 Shortcuts disabled while typing in inputs<br>👁️ Context-aware per active view<br>💾 No configuration required |
| **🖨️ Print & Reporting**<br>✅ Print practice cards<br>✅ Print quiz review<br>✅ Hide header/toolbar/pagination on print<br>✅ Avoid card page-breaks<br>✅ Black-on-white print theme<br>✅ Export CSV/JSON | 🖨️ Offline study sheets<br>👨‍🏫 Classroom handouts<br>📝 Parent/teacher progress evidence<br>🗂️ Physical archives<br>♿ Accessible paper format | 🔐 Print uses local data only<br>👁️ Print styles remove interactive chrome<br>⚠️ Review print includes answers |
| **🔐 Privacy & Local-First Storage**<br>✅ No login<br>✅ No server account<br>✅ No telemetry<br>✅ No ads<br>✅ No location tracking<br>✅ No cloud sync<br>✅ All progress on-device<br>✅ IndexedDB + localStorage | 🛡️ Private study data<br>🚫 No third-party profile<br>✈️ Works without internet<br>📱 One profile per browser/device<br>🗂️ User controls backups | 🔐 Data is not encrypted at rest by the app<br>⚠️ Anyone with device/browser access can view progress<br>💾 Clearing browser data deletes progress unless backed up<br>📤 Backups/exports are the user’s responsibility |
| **⚙️ Loading, Errors & Reliability**<br>✅ Branded loading overlay<br>✅ Progress-aware loading message<br>✅ Retry button on failure<br>✅ Fetch error handling<br>✅ Invalid dataset detection<br>✅ Graceful IndexedDB fallback<br>✅ Toast error messages<br>✅ Confirmation dialogs<br>✅ Empty-state screens | 🛡️ Clear feedback instead of silent failure<br>🔁 Recover from network issues<br>🧯 Prevent accidental destructive actions<br>📭 Helpful empty states<br>⚡ Resilient local storage | 🔐 Errors shown locally only<br>💾 Fallback still allows practice if IndexedDB is unavailable<br>🔄 Retry re-runs initialization<br>📋 No crash-prone blank screens |
| **🧱 Data Normalization & Cleanup**<br>✅ Label stripping (Latin + Urdu)<br>✅ Separator removal<br>✅ Noise-line filtering<br>✅ Fragment merging<br>✅ Answer-key detection<br>✅ Category inference<br>✅ Positional option letters<br>✅ Unicode/NBSP handling<br>✅ RTL-safe parsing | 🧹 Clean, readable options<br>🚫 No duplicated “A / اے / بی” labels<br>🛡️ Ordinary Urdu words are not truncated<br>📊 Stable option ordering<br>🎯 Accurate answer mapping | 🔐 Runs entirely on-device<br>💾 Raw dataset remains untouched<br>🔄 Re-applied on every load<br>🧪 Tested against all 41,744 questions |
| **🛠️ Developer Tooling**<br>✅ PWA build script<br>✅ Icon generation<br>✅ Manifest generation<br>✅ Service worker generation<br>✅ HTML auto-injection<br>✅ JSON→CSV converter<br>✅ CSV→JSON converter<br>✅ English/Urdu merger<br>✅ Sequential bilingual merger<br>✅ Question rewriter<br>✅ NLTK setup helper<br>✅ Web scraper<br>✅ TXT→JSON converters<br>✅ TXT→Word exporter<br>✅ Gemini model lister | 🏗️ Repeatable builds<br>🖼️ Consistent icon set<br>📦 Easier data pipeline<br>🧩 Modular data preparation<br>📝 Bulk translation workflow<br>📄 Multiple output formats<br>🤖 Optional AI-assisted translation | 🔐 Tooling is separate from the app<br>⚠️ Some scripts require third-party packages/API keys<br>🚫 Never commit real API keys<br>👁️ Not needed by end users |

---

## 🔬 Detailed Module Breakdown

### 1. 🏠 Dashboard & KPI Strip

**What it is:** The top statistics area shown above every practice screen. It gives the learner an immediate, always-visible summary of their entire study profile.

**Why it exists:** A learner needs to know, at a glance, how much they have done, how accurate they are, whether they are consistent, and whether they are on track for today.

**What it contains:**
- Total Bank — total number of loaded questions.
- EN/UR split — how many English and Urdu questions exist.
- Answered — how many unique questions have been answered.
- Overall progress bar — answered ÷ total bank.
- Accuracy — correct ÷ answered.
- Correct/wrong split.
- Study streak — consecutive active days.
- Best streak — all-time record.
- Daily goal — today’s answered count vs target.
- Daily progress bar.
- Streak banner — motivational message.
- Inline achievement badges — first four achievements plus unlock count.

**How it connects:** Every answer, quiz finish, flashcard “Got It”, daily-goal change, import, custom question, and reset triggers an update. It is the single source of truth shown across the app.

**Business benefit:** Keeps motivation high, makes progress visible, and gives the learner a reason to return daily.

---

### 2. 📚 Question Bank

**What it is:** The complete set of 41,744 bilingual MCQs loaded from `data/mcqs_bilingual_sequential2.json`.

**Why it exists:** To provide a large, exam-oriented practice library without requiring the user to prepare questions.

**Key behaviors:**
- The app fetches the JSON once, then caches it in IndexedDB in chunks of 2,500 questions.
- Questions are normalized on load: labels are stripped, separators removed, noise filtered, fragments merged, categories inferred, and answer keys detected.
- English and Urdu versions of the same question are paired by adjacent IDs when their languages differ.
- Questions without a correct answer are marked “No Answer Key” and excluded from quizzes.
- Custom and imported questions are appended to the in-memory bank and stored separately.

**Business benefit:** A huge ready-to-use bank, fast repeat loads, offline availability, and a clean reading experience.

---

### 3. 🔍 Search, Filters, Sorting & Pagination

**What it is:** The discovery layer of the practice page.

**Capabilities:**
- Global search across question text, options, notes, and IDs.
- `#123` or `123` jumps to a specific question.
- Status filters: All, Unanswered, Correct, Incorrect, Bookmarked, With Notes.
- Language filters: All, English, Urdu.
- Category filter with live counts.
- Sorting: ID ascending, ID descending, Unanswered first, Incorrect first, Random.
- Page size: 10, 20, 50, 100.
- Jump-to-ID control.
- Reset Filters button.
- Pagination with first/previous/next/last and nearby pages.

**Business benefit:** The learner can target exactly what they need — weak areas, a subject, a language, saved questions, or a known question number.

---

### 4. 📝 Practice Mode

**What it is:** The main study screen where one question is answered at a time with instant feedback.

**Workflow:**
1. Choose filters.
2. Read the question (Urdu cards render right-to-left).
3. Click an option.
4. The answer is locked and saved with a timestamp.
5. Correct/incorrect feedback appears.
6. If wrong, the correct option is shown.
7. Use “Try Again” to clear that single answer.
8. Use bookmark, note, or translation buttons as needed.

**Edge cases handled:**
- No answer key → answer is recorded but correctness is unknown; a warning badge is shown.
- Already answered → options are disabled until “Try Again”.
- Custom question → “Custom” badge.
- Paired translation → translation button appears only when a genuine pair exists.

**Business benefit:** Immediate feedback accelerates learning and prevents repeated mistakes.

---

### 5. 🌐 Bilingual Pairing & Translation

**What it is:** A system that links an English question with its Urdu counterpart.

**How it works:** The app checks adjacent IDs (odd/even) and verifies that the languages differ. If so, a translation button appears.

**What the learner sees:** The paired question text, pair ID, and — when the current question has been answered — the correct answer in the paired language.

**Business benefit:** Supports both Urdu-medium and English-medium learners and reinforces understanding through translation.

---

### 6. 🔖 Bookmarks & 📓 Notes

**Bookmarks:** A personal revision list. Bookmarks can be filtered, quizzed, and studied as flashcards.

**Notes:** A private per-question notebook for mnemonics, explanations, references, or reminders. Notes are searchable, shown on the card, included in CSV exports, and preserved in backups.

**Business benefit:** Turns the app from a question viewer into a personal study system.

---

### 7. 🃏 Flashcards

**What it is:** An active-recall mode where the answer is hidden until the learner chooses to reveal it.

**Pools:** Current filtered bank, bookmarked, incorrect, unanswered.  
**Languages:** All, English, Urdu.  
**Actions:** Reveal, translate, bookmark, needs review, got it, previous, next, shuffle.  
**Limit:** The deck is capped at 200 cards for performance.

**Business benefit:** Fast, repetitive recall practice that strengthens memory.

---

### 8. 🎮 Quiz Engine

**Configuration options:**
- Presets: 10, 25, 50, 100.
- Custom count: 1–200.
- Time: none, 5, 10, 20, 30, 60 minutes.
- Pool: all, unanswered, incorrect, bookmarked.
- Mode: practice (instant feedback) or exam (graded on submit).
- Language: all, English, Urdu.
- Category: all + 9 subjects.
- Shuffle options.

**During the quiz:**
- One active quiz at a time.
- Question navigator palette.
- Flag/unflag.
- Previous/next.
- Timer with warning states.
- Auto-submit at zero.
- Keyboard shortcuts.
- Exit confirmation.

**After the quiz:**
- Score, percentage, correct, incorrect, skipped, time.
- Retake same, review wrong, review all.
- Review filters and print.

**Business benefit:** Simulates real exam pressure and provides a structured improvement loop.

---

### 9. 📈 Analytics & Reporting

**Time ranges:** All time, last 30 days, last 7 days, today.

**KPIs:** Average accuracy, answered, correct total, best/current streak, study time estimate, quizzes completed, bookmarks/notes count.

**Visuals:** 7-day activity bar chart, category accuracy horizontal bar chart, category breakdown table, recent quiz history table.

**Exports:** Full JSON backup and CSV progress report.

**Business benefit:** Data-driven study decisions and portable progress records.

---

### 10. 🏅 Achievements, Streak & Daily Goal

**Achievements:** Nine milestones covering volume, accuracy, streak, and quiz excellence.

**Streak:** Increments on consecutive active days; resets after a gap of more than one day.

**Daily goal:** Configurable 5–500 questions per day, with a progress bar.

**Business benefit:** Habit formation and motivation.

---

### 11. ➕ Custom Questions & Imports

**Custom MCQ form:** Question, options A–D, correct option, category. Adds immediately to the bank.

**Import:** A JSON array of questions is validated, assigned new IDs, stored as custom, and made available everywhere.

**Business benefit:** Adapt the app to a specific school, academy, or syllabus.

---

### 12. 💾 Backup, Restore & Exports

**Backup contents:** Settings, daily activity, answers, bookmarks, notes, quiz history, custom questions.

**Restore behavior:** Replaces answers/bookmarks/notes/history, merges settings, adds missing custom questions.

**CSV report:** One row per answered question with category, language, correctness, selected option, timestamp, and note.

**Business benefit:** Data portability, disaster recovery, and sharing with teachers/parents.

---

### 13. 🧹 Data Maintenance

- **Clear Incorrect Answers** — removes wrong answers so they become unanswered again.
- **Reload Source JSON** — re-fetches and re-indexes the base bank while keeping progress.
- **Reset All Progress** — clears answers, bookmarks, notes, quiz history, streak, and daily activity. Custom questions remain.

**Business benefit:** Safe, user-controlled maintenance without reinstalling.

---

### 14. 📱 PWA, Offline & Installation

**What it includes:** Manifest, icons, service worker, precache, runtime caching, offline fallback, install prompt, standalone display.

**How it helps:** The app can be installed on a phone/desktop, opens like a native app, and works offline after the first successful load.

**Requirement:** HTTPS or localhost for service-worker registration.

---

### 15. 🎨 Theme, Responsive Design & Print

**Theme:** Light and dark, persisted locally, charts recolor automatically.

**Responsive:** 5-column KPI grid on desktop, 3-column on tablet, 2-column on mobile; single-column quiz layout on small screens.

**Print:** Hides navigation, toolbar, pagination, toasts, footer, and KPI strip; avoids card page breaks.

---

### 16. 🔐 Privacy, Security & Access

- No login, no server account, no cloud database.
- No analytics, tracking, ads, or location access.
- All progress is stored in the user’s browser profile.
- Data is not encrypted at rest by the app; device/browser security is the protection layer.
- Clearing browser/site data deletes progress unless a backup exists.
- Backups and CSV exports contain personal study data and should be stored safely.
- The app is suitable for shared-family devices only if users are comfortable sharing one progress profile.

---

### 17. 🛠️ Developer Tooling & Data Pipeline

The `scripts/` folder contains optional utilities used to build and maintain the app:

- **PWA builder** — generates icons, manifest, service worker, offline page, and injects links/scripts.
- **converter.py** — JSON ↔ CSV translation workflow.
- **merger.py / merger2.py** — merge English and Urdu datasets; merger2 creates sequential bilingual IDs.
- **rewrittenqs.py / urrewrittenqs.py** — question rewriting and AI-assisted Urdu translation helpers.
- **rurn.py** — downloads required NLTK packages.
- **scrap.py** — scrapes PakMCQs pages.
- **tohtml.py / tohtml2.py** — parse structured TXT into JSON.
- **toword.py** — export questions to Word.
- **listmodel.py** — list available Gemini models.

These are not required for normal app use.

---

## 🏆 System Highlights

| 🌟 Category | 🎯 Key Achievements |
|---|---|
| **📚 Content Scale** | 41,744 bilingual MCQs, 247,459 options, 9 categories, English + Urdu pairing |
| **🔐 Privacy** | No login, no server, no telemetry, no ads, no location tracking; all data stays on the device |
| **📱 Accessibility** | Responsive layout, RTL Urdu support, keyboard shortcuts, print styles, large readable typography |
| **🎮 Learning Design** | Practice mode, flashcards, timed exams, instant feedback, review loops, bookmarks, notes |
| **📊 Data Intelligence** | KPI dashboard, streak tracking, daily goals, 9 achievements, category analytics, quiz history |
| **💾 Reliability** | IndexedDB caching, offline mode, backup/restore, local mirrors, graceful fallbacks |
| **🌐 Portability** | Static deployment, PWA install, GitHub Pages/XAMPP compatible, no backend |
| **🧹 Data Quality** | Label stripping, noise filtering, answer-key detection, category inference, malformed-option cleanup |
| **⚡ Performance** | 2,500-question chunking, pagination, debounced search, cached assets, lazy chart rendering |
| **🛠️ Maintainability** | Single-file app core, modular methods, separate data pipeline scripts, documented configuration |

---

## 📋 Non-Functional Characteristics

| Area | Detail |
|---|---|
| **Performance** | First load downloads ~28.9 MB JSON; subsequent loads use IndexedDB chunks. Practice pages render 10–100 cards. Search is debounced. |
| **Scalability** | Designed for a single local learner; question bank can grow via custom/imported data. |
| **Availability** | Fully offline after first load; no server dependency. |
| **Compatibility** | Chrome 80+, Firefox 75+, Safari 13+, Edge 80+. |
| **Maintainability** | Clear class-based structure, named methods, centralized constants, separate data scripts. |
| **Usability** | Bilingual, RTL-aware, keyboard-friendly, mobile-first, instant feedback. |
| **Reliability** | IndexedDB fallback, retry on load failure, confirmation dialogs, input validation. |
| **Portability** | Works from any static host; progress can be moved via backup. |
| **Localization** | Full English UI + Urdu question content; RTL rendering; no separate UI language toggle. |

---

## ⚠️ Known Limitations

- No multi-device sync or cloud account.
- One progress profile per browser/device.
- No UI to edit or delete individual custom/imported questions.
- No UI to edit the base question bank.
- No image or audio questions.
- No separate explanation field (use personal notes).
- UI labels are English; question content is bilingual.
- Category inference is heuristic and may occasionally misclassify.
- Study time is an estimate, not a stopwatch.
- Source data contains some malformed/duplicated entries; the normalizer cleans most but not all.
- First load requires ~28.9 MB JSON download.
- PWA/service worker requires HTTPS or localhost.
- Chart.js and Workbox are CDN-loaded; first use requires internet.
- Data is not encrypted at rest by the app.
- Restore replaces collections rather than merging them.
- No automatic backup scheduling.
- Some private/incognito browser modes restrict storage.

---

## 🆕 Recent Updates Reflected in This Report

| Update | Detail |
|---|---|
| **Option label cleanup** | Source labels (`A.`, `B)`, `اے`, `بی`, `سی`, `ڈی`, `ج`, `ب`, `د`, etc.) are stripped from option text. |
| **Safe Urdu parsing** | A separator is required after a label, so ordinary words beginning with `س`, `ب`, `د`, etc. are not truncated. |
| **Positional option letters** | A/B/C/D badges always match the option slot, even when the source label is wrong or missing. |
| **Stray noise removal** | Author/credit lines after a complete option set no longer merge into the last option. |
| **Unlabeled option sets** | Questions with no lettered options remain separate choices instead of collapsing into one string. |
| **Answer-key preservation** | A correct option beyond the standard four is still preserved. |
| **Custom question storage** | New custom questions store clean option text without baked-in labels. |
| **Documentation set** | `readme.md`, `FEATURES.md`, and `CLIENT-README.md` fully updated. |

---

## 👨‍💻 Created By

<div align="center">

**Yasin Ullah** — Bannu Software Solutions  
📱 WhatsApp: **0336-1593533**

*Building innovative educational technology solutions for Pakistan and beyond.*

</div>

---

> **Report version:** 2.0 — updated after the bilingual option-label cleanup, quiz/review, analytics, notes, import/export, and PWA improvements.  
> **Companion documents:** `readme.md` (bilingual full documentation) and `CLIENT-README.md` (simple Urdu client handbook).
