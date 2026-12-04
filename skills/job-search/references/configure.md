# Configure the job search

Read this at the first start, and when the user changes an input. `SKILL.md` step 2 says when. Ask the user questions one at a time; check the conversation history and saved records first so you do not ask for what is already available (the job text may already hold the answers).

## 1. Cadence

Collect user preferences for: `<search-interval>`, `<daily-report-time>` and `<daily-report-time-zone>` by asking the below question:

```
What do you prefer?

- Search interval = 1 hour
- Daily report time = 8am GMT

Respond "ok" or "y" to accept all; or something like "30 minutes, 10 am New York time"
```

## 2. Goal

Understand the user's (optional) goal (so you can work towards it) by asking the below question:

```
What is your goal?

1. Income -  Maximise earnings.
2. Career - Advance or restart career.
3. Change - Change industry/profession, gain experience/skills.
4. Ease - Flexible working arrangements.
5. Focus - Focus on personal interests and/or values.
6. Nothing specific
7. Specify something else

Select one to make results more satisfactory.
```

## 3. Ranking

Present options for ranking results to the user, for example:

```
Please specify your ranking preferences in order of importance, or leave blank for the default order (i.e. no ranking):

- Language
- CV/user-data Match
- Location (including commute or relocation limits)
- Minimum Salary = any (e.g. $18k/year)
- Workplace type = any (any | remote | hybrid | onsite)
- Employment Type = any (any | full-time | part-time | contract | freelance | temporary | seasonal | internship | apprenticeship)
- Schedule = any (e.g. days only, weekends off)
- Any other ranking criteria

For example: Remote, English language (This means a job being remote is the highest priority)
```

## 4. Save the answers

Save supplied preferences as well as exact ranking order, apply disclosed defaults and ask only for necessary missing information. Set the assignment ID and start once. Pause only work that depends on missing configuration.
