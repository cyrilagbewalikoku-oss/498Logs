---
name: SAGE identity is strictly optional — no email collection
description: SAGE must never collect emails or force identification. Identity is opt-in; anonymous use is the first-class path.
type: feedback
originSessionId: be8df7df-efc5-469b-995b-43250c90b3c6
---
SAGE does **not** take emails. Name collection is also optional, not a gate.

**Why:** The learner should be able to "zoom in and learn about AI use" immediately without identification. The tutor's value must not be gated on knowing who they are. Automatic identity matching (e.g., reading email from session memory) was explicitly rejected — the user corrected this mid-implementation on 2026-04-23.

**How to apply:**
- Session bootstrap must offer a binary: "do you want us to know you better, or just wanna have a chat?"
- **Anonymous branch:** route straight to content/practice (session-router, concept-explainer, scenario-runner, etc.) with no profile load or save. No `load_user_profile` call, no `save_user_profile` call.
- **Personalized branch:** route to onboarding, but even there name/email are optional — the learner volunteers, SAGE never demands.
- Do not add `email` fields to user-profile schema, do not extend `load_user_profile` to accept email, do not backfill profiles with email, do not read `userEmail` from memory context to auto-match.
- Existing profiles (`data/users/*.json`) may exist from prior sessions — they're preserved, but session start never auto-loads them.
