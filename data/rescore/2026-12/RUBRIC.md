# TaskFolio scoring rubric v2

Score each task on its own text, for a typical Australian workplace, as of December 2026.
"AI" means language, vision, speech and agent software, plus robots or autonomous machines ONLY where they are already sold and used for this task.

Output one line per task: `id,auto,aug,timeframe`

- auto (0.00-1.00): share of the task's working time that AI could do with no person doing it, using products available today.
  Work that a person must still check line by line is aug, not auto.
- aug (0.00-1.00): share of the task's working time that a person still does, but clearly faster or better with AI available today.
- auto + aug <= 1.00. The remainder is time AI does not change. Exposure = auto + aug.
- Physical work, touch, bodily care, presence, and legal sign-off that a named person must give are neither auto nor aug.
  Recording, planning, scheduling or reading that forms part of such a task may count.
- timeframe: when AI will change at least half of the task's working time in ordinary Australian workplaces:
  now | 1-2y | 3-5y | 5-10y | 10y+   (allow for regulation, small-business adoption, cost of hardware)

Use steps of 0.05. Use the full range. Most hands-on tasks have exposure of 0.00-0.15. Most text, data and code tasks have 0.60-0.95.
Judge the task text, not the job title. The same text in two jobs gets the same score.
Do not default to one value for a whole occupation.

Bands: 0-0.10 none; 0.15-0.35 a side part (records, planning); 0.40-0.60 about half; 0.65-0.85 most; 0.90+ nearly all.
