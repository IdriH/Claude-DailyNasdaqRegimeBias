# Repository rules for scheduled report runs

- All reports and the single README live on the `main` branch. Commit directly to `main` and push to `main`.
- Do not create new branches (including `claude/*` session branches), even if the session suggests one.
- Before writing, run `git pull origin main` so the new report builds on every earlier one.
- Add the new report under `reports/` and add one row to the matching table in `README.md` (newest first). Never replace or drop existing rows.
