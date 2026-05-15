<wizard-report>
# PostHog post-wizard report

The wizard has completed a deep integration of PostHog analytics into your React + Vite habit tracker app. PostHog was initialized in `src/main.tsx` using `posthog-js` and wrapped in a `PostHogProvider`. Event tracking was added to `src/App.tsx` for habit creation and deletion, and to `src/components/HabitCard.tsx` for habit completion and uncompletion. Environment variables are stored in `.env.local` and never hardcoded.

| Event | Description | File |
|---|---|---|
| `habit_added` | User adds a new habit with a name and emoji | `src/App.tsx` |
| `habit_completed` | User marks a habit as completed for today | `src/components/HabitCard.tsx` |
| `habit_uncompleted` | User unchecks a previously completed habit for today | `src/components/HabitCard.tsx` |
| `habit_deleted` | User deletes a habit permanently | `src/App.tsx` |

## Next steps

We've built some insights and a dashboard for you to keep an eye on user behavior, based on the events we just instrumented:

- [Analytics basics dashboard](/dashboard/1588419)
- [Habit activity over time](/insights/Z5GShybw) — Daily line chart of habits added, completed, and deleted
- [Daily active habit completers](/insights/zGdaaplV) — Unique users completing habits per day
- [Add-to-complete conversion funnel](/insights/xR1NiDM5) — Funnel from habit creation to first completion
- [Habit churn: deletions over time](/insights/E1O4b4Dz) — Bar chart comparing deletions vs additions (churn signal)
- [Total habits completed (last 30 days)](/insights/9ULSKeof) — Bold number KPI for total completions

### Agent skill

We've left an agent skill folder in your project at `.claude/skills/integration-react-vite/`. You can use this context for further agent development when using Claude Code. This will help ensure the model provides the most up-to-date approaches for integrating PostHog.

</wizard-report>
