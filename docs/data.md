# Managing your data

## Choose an export

Go to <strong class="fn-action fn-gear">Settings</strong> → **Workout Data Export** and choose what you want to save.

| What you need | Select | File |
| --- | --- | --- |
| A backup including templates, goals, rules, measurements, and preferences | Export All Data | FitNotesBackup.fnw |
| Completed workouts to share with another FitNotes user | Export Workouts → Importable Attachment | FitNotesWorkouts.fnw |
| Completed workouts for a spreadsheet | Export Workouts → CSV | FitNotesWorkouts.csv |
| Your exercise catalog | Export Exercise Definitions | FitNotesExercises.fnw |

To save a single workout, open it and tap <strong class="fn-action fn-share">Export</strong>. Use **Export as CSV To Email** to send a CSV to saved recipients after each workout.

## Import a file

1. For CSV files, check <strong class="fn-action fn-gear">Settings</strong> → **Units** first. FitNotes uses your current weight and distance units when the file doesn't specify them.
2. In the iOS **Files** app, open the file in FitNotes. If Files previews it, tap <strong class="fn-action fn-share">Share</strong> and choose **FitNotes**.
3. Read the confirmation, then approve the import. For CSV files, review the imported and skipped counts.

**CSV** adds completed workouts. FitNotes skips workouts with matching IDs. For older files without IDs, it compares the workout name, start time, and end time.

**FNW** merges records by their unique IDs. Matching records can be updated, so importing an older backup can change data you've edited since the export. Unrelated records remain in place.

!!! warning
    Save a fresh copy with **Export All Data** before restoring a backup. If FitNotes warns that an import will overwrite all data, continue only if you intend to replace your current data.

## Edit a workout CSV

Start with an exported CSV and keep the English column headers. Save it as a UTF-8, comma-separated file. Keep the workout name, exercise column, and valid start and end times with time zones. Set order follows row order.

New exports use decimal points regardless of app language. Older decimal commas are accepted. Quote a value like `"72,5"` so the comma stays inside one field. Enter times for timed sets in seconds.

CSV preserves workout notes and body weight, but leaves out superset structure, exercise and superset notes, rest times, and other body measurements. Use **Export All Data** if you need those details.
