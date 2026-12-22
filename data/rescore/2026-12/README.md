# Task rescore, December 2026

New task-level scores for all 361 occupations. `public/data/pipeline/output/tasks_cache.json` is built from `tasks.csv`.

| Occupations | Count | Old mean exposure | New mean exposure |
|---|---|---|---|
| Kept their task list | 230 | 79% | 46% |
| Got a new task list | 131 | 89% | 43% |
| All | 361 | 82% | 45% |

In the second row the tasks changed as well as the scores, so only the first row compares similar lists.

## Files

- `RUBRIC.md`: the scoring rules.
- `tasks.csv`: 6,616 tasks. `auto` and `aug` are `automation_pct` and `augmentation_pct` in `tasks_cache.json`. `exposure` is their sum.
- `occupations.csv`: one row per occupation. `exposure` is the plain mean over its tasks.

`task_source` in `tasks.csv`:

- `existing`: text kept from the earlier `tasks_cache.json`. Its original source is not recorded there.
- `onet`: task text from `data/onet-full.json`, with the O\*NET SOC code and task ID. The scores are not from O\*NET.
- `generated`: task text written by Claude Opus 5.6.

`task_fit` in `occupations.csv`:

- `ok`: no reviewer reported a problem with the list.
- `close_match`: the tasks cover only part of the occupation (47 occupations).

## Method

- Claude Opus 5.6 scored each task from its text with the rubric. Scorers did not see the old scores.
- 131 occupations had tasks for a different job, or placeholder tasks. They got new lists.
- Reviewers read every list. Each problem they reported was checked by a second reviewer before a task was removed.
- Tasks with identical text have the same score.

## Limits

- No person has reviewed the scores. The second scorer was also Opus 5.6, so agreement (mean difference 5.5 points on 150 tasks) shows consistency, not accuracy.
- Some wrong task lists can remain.
- The website reads Cloudflare D1, not `tasks_cache.json`. These scores do not appear on the site until D1 is updated.
- `course_task_mappings_final.json` still names 15 task IDs that are no longer in `tasks_cache.json`.
