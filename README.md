# Campus Nest

**A study and campus app for Nigerian university students.** It launches first at the University of Lagos, with more schools to follow.

🔗 **Live:** [campusnest-app.vercel.app](https://campusnest-app.vercel.app)

This repo is a showcase only. The app's source code lives in a private repository.

<p>
  <img src="screenshots/1-welcome.png" width="200" alt="Welcome screen" />
  <img src="screenshots/2-study-materials.png" width="200" alt="Apex Study, materials list" />
  <img src="screenshots/3-reading-mode.png" width="200" alt="PDF reader in reading mode" />
</p>
<p>
  <img src="screenshots/4-quick-check.png" width="200" alt="Quick check questions on a PDF page" />
  <img src="screenshots/5-flashcard-drop.png" width="200" alt="Flashcard drop review" />
  <img src="screenshots/6-page-a-day.png" width="200" alt="Page a Day" />
</p>

---

## The problem

Studying at a Nigerian university usually means juggling several apps:

- **Course news is scattered.** Test dates, venue changes and deadlines get lost in busy WhatsApp groups. If you miss one message, you can miss a test.
- **Material is everywhere.** Lecture PDFs, slides and voice notes sit in chats, downloads folders and Telegram channels. Few of them are ever opened twice.
- **Revision is left to the end.** Most students cram the week before exams, which is the least effective way to remember anything.

Campus Nest puts course alerts, study material and revision tools in one place. It also nudges students to study a little every day, without needing to be told.

## Main features

### 📚 Apex Study space
A study space built around each student's registered courses.
- **Materials:** upload PDFs, Word files, audio and video per course, and sort them by topic.
- **PDF reader:** a sharp reader built on PDF.js. It supports pinch zoom, search, page thumbnails, a reading mode that reflows text for phones, and offline copies of saved files.
- **Flashcards:** select text on a page and turn it into a card. "Jump to" takes you back to the exact page the card came from.
- **Also included:** a notepad, a 5-point CGPA calculator and a timetable.
- **Course library:** course reps can share material with everyone taking the course.

### 🔔 Course test alerts (ClassAlert)
- Course reps post tests, assignments, venue changes and cancellations.
- Every student registered on the course gets the alert, then a reminder the day before and an hour before.
- Students who join late still receive alerts that are coming up.
- When a test or exam is announced, the app offers to switch the student's flashcards into **exam prep** for that course.

### 🤖 Telegram bot
@CampusNestAppBot delivers alerts and flashcards in Telegram, the app students already check. Commands include `/today`, `/week`, `/card` and `/mycourses`. The bot also keeps each department-level channel organised and labelled by programme.

### 🃏 Flashcard drops
- A few flashcards arrive at times each student chooses (for example 7am, 1pm and 8pm), by push notification or Telegram.
- Quiet hours are respected, and students can also spread drops through the day.
- Tap a drop to review it: flip each card, then mark it **Again** or **Got it**.
- If a student pins a course or has a test coming up, most cards come from that course.

### ✨ AI flashcards from PDFs
- Generate a set of flashcards from a lecture PDF in seconds.
- Every PDF page has a **Quick check**: five multiple-choice questions on that page's content.
  - Questions are written once and shared by every student reading the same page.
  - Covers, contents pages and other pages without real content are skipped.
  - A question you get wrong becomes a review card for the next day.

### 📲 Push notifications
- Campus Nest installs to the home screen as an app (PWA) and sends push notifications on Android and iPhone.
- Each student chooses how to be notified: in the app, on Telegram, or both.
- Every notice is also saved in an in-app inbox (the bell).

### 📖 Page a Day
- Each day, read one page of your own notes, then answer three short questions on it.
- The app picks the page: the course with the nearest test, a course you pinned, or the file you were last reading.
- Questions are prepared overnight, so they're ready when you open the app.
- Streaks and an optional daily reminder keep the habit going.

## The psychology behind it

Campus Nest follows a few well-established findings from learning science and behavioural psychology:

- **Spaced repetition (the forgetting curve).** Memory fades quickly unless material is reviewed, and each review makes it last longer. Flashcards come back on a schedule (1 day, then 3 days, then a week). Drops keep that review small and frequent instead of leaving it all for exam week.
- **Retrieval practice (the testing effect).** Recalling an answer strengthens memory more than rereading it, so the app asks questions instead of only showing text. That's why it has flashcards, Quick checks and Page a Day questions. A wrong answer is kept and asked again later.
- **Reinforcement.** Each small win gets immediate feedback: a green tick, a "Done for today ✓", a streak count. Behaviour that is rewarded is more likely to be repeated.
- **Nudges and small habits.** Defaults do most of the work. Drops arrive at sensible times, suggested courses come pre-ticked, and Page a Day asks for one page, not one chapter. A task that small is easy to start. Exam prep is offered at the moment a test is announced, when students are most motivated.
- **Social proof.** Students see that classmates take the same courses ("Taken by 12 classmates"). They can add the flashcard sets classmates share, which makes studying feel like a group effort.

## Tech stack

| Part | Technology |
|---|---|
| App | Next.js (App Router) + TypeScript, installable as a PWA with an offline service worker |
| UI | Tailwind CSS + shadcn/ui, dark and light themes, built mobile-first |
| Backend | Supabase: Postgres with row-level security, Auth (email codes + Google), Storage, Realtime |
| Hosting | Vercel |
| Scheduling | Supabase pg_cron calls the app every 5 minutes for drops, reminders and alerts |
| Messaging | Telegram Bot API, plus Web Push (VAPID) for app notifications |
| PDFs | PDF.js with app-owned controls, text layer, search and reading mode |
| AI | Google Gemini, used for flashcard generation and page questions, with a backup model and response-time logging |
| Payments (planned) | Paystack |

The app is **multi-school from day one**:
- every record belongs to a school, and the database keeps each user inside their own school;
- roles (course rep, school admin and others) are stored separately and granted only by approval;
- every approval is written to an audit log.

## How I built it with Claude

Campus Nest started with Apex Study. My classmate Oluwadamilare Emmanuel Afuwajomo came up with the idea and the name: we ran a WhatsApp study group where we taught our classmates before tests, and Apex Study grew out of those sessions. I'm the developer. I turned the idea into a working app with **Claude Code**, Anthropic's AI coding agent, and it's my first app of this size.

- **We shape the product together.** Emmanuel brought the Apex Study idea and how students actually study. I wrote the build roadmap (10 phases), made the design calls, and decided how each feature should behave for students on our campus.
- **Claude did most of the engineering.** It wrote and refactored the code, designed the database tables, security rules and migrations, and explained each step in plain language as it went.
- **Every feature was tested in a real browser.** Claude ran a production build at phone size, signed in with throwaway test accounts, and clicked through each feature before anything was committed.
- **Rules carried across sessions.** A project notes file held the standing rules: no secrets in code, security rules on every table, skeleton loaders on every page. Every session followed them.

Working this way let two students ship work that would normally need a full team, while we still understand and own every decision.

---

*Screenshots show a demo student account with sample notes, taken at phone size (375 × 812).*
