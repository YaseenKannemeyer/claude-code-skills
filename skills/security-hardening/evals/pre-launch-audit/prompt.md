---
tags: [security-hardening]
max_turns: 40
timeout_seconds: 1200
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, WebFetch]
---

We launch next week. Can you go through the whole app (Expo client + Supabase edge functions in supabase/functions) and make sure it's secure? Hide any keys, check env vars, make sure admin stuff is protected, add rate limiting where needed, and check the production settings.
