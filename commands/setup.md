---
description: Set up your job search - create your profile and folders, then pick your first steps
---

Use the `interview-first:job-search-core` skill.

1. If `job-search/profile.md` already exists, read it, give a three-line summary (targets,
   constraints, applications so far) and ask what they want to work on. Stop.
2. Otherwise, ask for their current CV (a file, pasted text or a link) and stop until it
   arrives.
3. Copy `profile-template.md` from the `interview-first:job-search-core` skill's folder to `job-search/profile.md`, fill in what the
   CV shows, and mark every skill as Strong, Limited or Gap from the evidence. Anything you
   can't tell goes under Unknown. Leave out the sensitive details listed in section 5 of
   `interview-first:job-search-core` (date of birth, full address, ID numbers, photo and so on), even if
   the CV includes them, and tell the user what you left out and why.
4. Ask the remaining questions in one short message: target titles, locations and work
   pattern, office-day and travel limits, pay target and floor, notice period, right to
   work, and what they want their next role to move them towards. Stop and wait.
5. Write their answers in, create `job-search/tracker.csv` from `tracker-template.md` in
   the `interview-first:application-tracker` skill's folder, create
   an empty `job-search/outcomes.md`, and if the folder is a git
   repository make sure git ignores `job-search/`.
6. Offer a daily job search in one short question: "Would you like me to search for new
   roles every weekday morning and add the best to your tracker?" Ask nothing else in that
   message, and stop and wait for the answer. If they say yes, follow the "Setting it up as
   a daily task" section of the `interview-first:daily-job-search` skill. If they say no, tell them they can
   run `/interview-first:search` any time or `/interview-first:schedule` later.
7. Only after that, suggest the first three steps from `60-day-interview-plan.md`
   in the `interview-first:application-tracker` skill's folder.
