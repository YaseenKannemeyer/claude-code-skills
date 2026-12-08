---
tags: [performance-quick-wins]
max_turns: 40
timeout_seconds: 1200
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash, WebFetch]
---

The transactions list takes 4 seconds to load with 300 rows and the dashboard query is hammering the database. I think it's N+1 (one query per transaction for the category and the payer). Fix the 5 usual things: N+1, indexes, caching, lazy images, and make the 'mark as settled' toggle feel instant.
