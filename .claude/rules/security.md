# Repository-specific safety

- Never put credentials, auth tokens, real answers or personal records in prompts, screenshots, fixtures or logs. Use synthetic data. Public tutorial work needs no API environment file.
- Do not print `.env` files. Document configuration by variable name and use `.env.example` only for placeholders. Do not add secrets to `REACT_APP_*`; frontend build variables are public.
- Preserve the public tutorial's lack of account/network persistence. Changes to legacy JWT handling, CORS, result access or DB settings need review of actual authorization, not comments.
- Do not run deployment, schema synchronization, startup SQL or production migrations as a side effect of verification. Build/typecheck do not require starting the database-backed API.
- Medical content, node edges and translations that change clinical meaning are a separate content-review concern. Do not infer corrected treatment instructions from model knowledge or software tests.
- Rules are guidance, not a sandbox. Keep normal tool permission prompts; no blanket Bash permissions or automatic deploy hooks are supplied.
