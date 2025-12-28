# Weekly Pipeline Review

> Builds on `commands/pipeline-review.md` by detailing the weekly CRM-focused checklist.

## Steps
1. Pull the latest CRM export (e.g., full opportunity list) and save it as `weekly-pipeline.csv`.
2. Filter for deals marked open and note the `last_activity_date` column.
3. Flag any deals where `last_activity_date` is more than 14 days ago as **stalled** and note the owner.
4. For each stalled deal, write a short summary of the next action needed (reach out, update forecast, etc.) and assign the owner responsibility for that action.
5. Compile the summaries into the weekly review doc or meeting notes so the sales leader can address the flags quickly.

## Output
- A refreshed `weekly-pipeline.csv` with stalled deals tagged and owners assigned next steps.
- A concise summary of next actions aligned with the weekly review cadence.
