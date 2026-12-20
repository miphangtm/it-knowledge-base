# Writing good ticket notes

Clear notes help the next technician, speed up escalations and build the knowledge base. Every ticket should answer: what was wrong, what you checked, what fixed it, and whether the user confirmed.

## Template
```
Issue:       What the user reported, in their words
Impact:      Who is affected and how badly (one user / team / site; can work or can't work)
Checked:     What you tested and what you found
Action:      What you changed
Result:      Fixed / workaround / escalated to whom and why
Confirmed:   User confirmed working (yes/no, date and time)
```

## Example
```
Issue:       "Can't print to the Level 2 printer."
Impact:      1 user, can print to another printer as a workaround.
Checked:     Printer online, other users printing OK. User's queue had 4 stuck jobs.
Action:      Cleared print queue and restarted the Print Spooler service.
Result:      Fixed. Test page printed.
Confirmed:   Yes, user confirmed by phone 20/12 10:42.
```

## Tips
- Write for someone who has never met the user
- Record error messages word for word, or attach a screenshot
- If you escalate, say what you already tried so the next person doesn't repeat it
- Never record passwords in tickets
