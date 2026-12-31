<div align="center">

# TrackItOut

**Money · Nutrition · Training · Habits**

A daily planner for the things you spend, eat, lift and learn.

**[Explore the interactive sample tour](https://trackitout.vercel.app/)** · [Five themes](#five-themes) · [Daily workflows](#daily-workflows) · [Engineering](#engineering)

</div>

![Solstice theme showing Abhinav’s daily brief, the planner and quick entry controls](screens/Solstice.png)

> **Product preview** · All five screenshots use a fictional dataset. The balances, meals, workout sessions and habit logs are examples.

## Why I built it

I started with **Daily Expense Tracker** to understand where my money went. Then I realized that one ordinary lunch raised two questions. How much did I spend? How much protein did I get?

I extended the original finance app into TrackItOut so I could answer both questions in one place. The same idea shaped the training log and study journal. Record a few details while they’re fresh, then come back at the end of the week to see what changed.

## Five themes

Each theme opens the planner to a different page. Turn the page to reach the other four without changing your theme. **Solstice**, shown above, starts with a warm, editorial summary of the day.

| Grove · Habit journal | Signal · Weekly spending |
|:---|:---|
| [![Grove theme with mint lettering and a checklist of daily habits](screens/Grove.png)](screens/Grove.png) | [![Signal theme with a lime weekly spending chart and compact entry controls](screens/Signal.png)](screens/Signal.png) |
| Check off a habit and see what remains. | Compare daily expenses across the last seven days. |
| **Opal · Food and water** | **Cinder · Training log** |
| [![Opal theme with a violet nutrition planner showing energy, protein and water](screens/Opal.png)](screens/Opal.png) | [![Cinder theme with a coral workout planner and planned training session](screens/Cinder.png)](screens/Cinder.png) |
| Check intake against personal targets. | See the next session before heading to the gym. |

Select a screenshot to inspect the full-size interface.

## Daily workflows

| Area | An example from the day |
| --- | --- |
| **Finance** | Type `250 Lunch`, review the amount and category, then save it against an account. Track budgets, transfers and savings goals alongside expenses. |
| **Nutrition** | Select a food and portion. Review calories, protein, carbohydrates and fat before logging the meal. Set a personal water goal. |
| **Fitness** | Save a routine once. On the next training day, load it and adjust weights and reps as you finish each set. Review personal records over time. |
| **Habits and study** | Record three array problems and keep each problem number, approach, code and notes together for revision. |
| **Analytics** | Pick a date range to compare spending, training frequency, nutrition and consistency. |
| **Copilot** | Ask why an entry failed. Copilot can use the most recent validation message to suggest a correction and an example. |

## Engineering

| Layer | Technology |
| --- | --- |
| Web client | React 18, React Router, Axios, Tailwind CSS and Lucide |
| Visualization | Three.js, Framer Motion, Recharts and CSS animation |
| API | Node.js 24, Express, JSON Web Tokens and bcrypt |
| Persistence | MySQL 8, mysql2 and transactional writes |
| Copilot | Account-scoped retrieval, local rules and optional Gemini, OpenAI or Anthropic providers |
| Testing | Node test runner, temporary SQLite fixtures and Jest |

### Design decisions

- **Fast entry.** Press **Ctrl+K** to start a draft, review the fields and save.
- **Accessible motion.** The planner supports keyboard rotation, pause and reduced motion. A static rendering keeps the page usable without WebGL.
- **Account boundaries.** The API derives the account from the signed session. Automated tests sign in two temporary users and check that private records stay separate while reference foods remain shared.

---

This public repository contains the product overview and screenshots only. Application code and deployment configuration are maintained privately.

