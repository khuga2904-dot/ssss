# AI Admin Assistant Pro

- `/` (src/routes/index.tsx): Thai sign-in (Google via Macaly broker, or email code). After sign-in it loads the user's saved data from Convex (`companies` table, one row per user) and opens the full app in an iframe (`public/app.html`, built from prototype 002).
- `public/app.html` keeps its state in localStorage key `aiap2.state.v1`; its `save()` also posts `{type:"aiap-save", state}` to the parent, which saves it to Convex (debounced ~1.2 s).
- A new account has no row, so the app starts with sample data.
- AI features are rule-based mock; no paid AI APIs.
