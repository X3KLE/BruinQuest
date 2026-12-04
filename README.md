# BruinQuest

A cybersecurity course that feels like a game, with lessons, quizzes, levels and an AI tutor.

**Made by [X3KLE](https://github.com/X3KLE)** · about 8,000 lines of code

![BruinQuest's dashboard](images/dashboard.png)

## What it does

- **Five units of cybersecurity**, from basic security ideas to running a security program.
- **Short lessons and quizzes.** Key terms are underlined in the text, and you need 80% to pass.
- **Streaks, levels and a leaderboard.**
- **An AI tutor** powered by Google Gemini. It's told which lesson you're on, and to guide you to the answer instead of doing the work for you.
- **AI study guides** made from a lesson.
- **A study schedule** you can export to your calendar.

| Lesson | Quiz |
|---|---|
| ![A lesson on the CIA Triad](images/lesson.png) | ![A knowledge check](images/quiz.png) |
| **AI tutor** | **Schedule** |
| ![The AI tutor's chat screen](images/ai-tutor.png) | ![Study schedule](images/schedule.png) |

*Shown with a demo account. The names, scores and rankings are made up.*

## How it's built

```mermaid
flowchart LR
  A["Website<br/>React and TypeScript"] --> B["40 API routes<br/>Express"]
  B --> C["Database<br/>MongoDB"]
  B --> D["AI tutor<br/>Google Gemini"]
  B --> E["Verification<br/>emails"]
```

- **Front end:** a React app with a dashboard, course pages, AI tutor, schedule, settings and an admin panel.
- **Back end:** an Express API with 40 routes for accounts, lessons, quizzes, progress, rankings, friends, study groups and AI.
- **Database:** nine MongoDB collections for users, courses, units, lessons, questions, attempts, progress, messages and groups.

Lessons and quizzes live in the database, so the course can change without rebuilding the site.

## Security to match the subject

A site about cybersecurity should practice it.

- Email verification and password reset links that expire
- Optional two-step sign-in, with trusted devices
- Passwords stored only as salted hashes
- Limits on sign-in attempts and on requests overall
- Input cleaned to stop database injection
- Checks that block other websites from making changes as you
- AI requests sent through the server, so the key never reaches the browser

## Where it stands

The messaging area is a prototype.

## Built with

React 19, TypeScript, Vite, Tailwind CSS, Express 5, MongoDB with Mongoose, and Google Gemini.

---

Made by [X3KLE](https://github.com/X3KLE), with help from AI coding tools including Claude. The code is private; this page is a showcase. See [all my projects](https://github.com/X3KLE/X3KLE).
