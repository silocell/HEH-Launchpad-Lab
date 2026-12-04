# HWL Systems status page

**status.civilinitiatives.org** (was lab.civilinitiatives.org) shows, live, whether the Launchpad, Chausima Mail, the Suite, Search and AI are working.

- It asks the server's public health page (`https://hehs-live.duckdns.org/hwl-admin/health`), which only says
  *up / partly / down / asleep / lockdown / restarting* for each part, with no names, versions or users.
- The night timetable uses the same rules as the server's sleep mode (school nights and weekends/holidays).
- **Recent problems** come from `incidents.json` in this repository. Add one like this (newest first):

```json
[
  { "date": "3 Dec 2026", "title": "Server disk space upgraded", "text": "Short, plain-English description.", "fixed": true }
]
```

This address used to be the Launchpad's test copy, which ran on the lab server (HEH-Homework-Supabase).
That server was retired in December 2026; the old test copy is still in this repository's history.

HWL Systems · made by Shiv Kumar.
