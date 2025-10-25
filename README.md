# Exam Builder Frontend

This project provides a browser-based interface for building, managing, and analysing exams that draw questions from a Supabase-hosted question bank. It is designed to work with the `questions` table structure described in the project brief.

The application is implemented as a standalone HTML/JavaScript experience that loads its dependencies from CDNs. No build tooling is required—open the `index.html` file in a modern browser to get started.

## Features

### Import
- Upload CSV or JSON files that match the Supabase `questions` table schema.
- Process files in batches with progress feedback and logging.
- Apply optional course labels and review status defaults while importing.
- Paste JSON directly into the browser if file uploads are blocked; the app validates the structure before inserting the data.

### Exam Generation
- Configure exam metadata (title, instructor, course, duration, instructions).
- Filter the question pool by course, review status, chapter text, keyword(s), and maximum pool size.
- Specify exact counts for question types and difficulty levels.
- Shuffle MCQ choices, toggle question IDs, and include an answer key.
- Export the generated exam to PDF (via `jsPDF`) or send it to the printer with clean formatting.

### Manage
- Review the most recently generated exam, update key fields, and sync changes back to Supabase.
- Look up any question by unique ID and inspect its full details.

### Statistics
- View global metrics (by course, type, difficulty) derived from the Supabase dataset.
- See exam-specific distribution summaries for the current exam.

### History
- Maintain a local (browser-only) history of generated exams for quick reopening.

## Project Structure

```
├── docs/                  # Optional project documentation (e.g., 10.md)
├── index.html             # Application entry point and layout
├── styles.css             # Styling for the interface and print layout
├── templates/             # Optional server-side templates (e.g., exam-template.php)
└── src
    ├── config.js          # Active Supabase configuration (placeholder values included)
    ├── config.example.js  # Supabase configuration template
    └── main.js            # Application logic
```

## Configuration

You can provide Supabase credentials directly in the browser or through a config file—pick whichever workflow is easiest.

### Option A: configure in the browser (recommended)

1. Open `index.html` in your browser.
2. Locate the **Supabase connection** card at the top of the Import tab.
3. Paste your Supabase project URL and anon key, then click **Save & connect**.
4. The credentials are stored in `localStorage` on that browser only. Use **Clear saved keys** to remove them at any time.

### Option B: configure via file

1. Open `src/config.js` and replace the placeholder values with your Supabase project URL and anon key.
   - If you prefer to keep credentials out of version control, you can copy `src/config.example.js` to another location and reference it locally instead.
2. Ensure the configuration looks like this:

   ```js
   window.__EXAM_BUILDER_CONFIG__ = {
     SUPABASE_URL: 'https://your-project.supabase.co',
     SUPABASE_ANON_KEY: 'your-public-anon-key',
   };
   ```

Regardless of the option you choose, ensure your Supabase project contains a `questions` table whose columns align with the import format (see the project brief for field definitions).

### Optional companion files

If you maintain supplemental assets alongside the frontend, keep them outside the core `src/` tree so they do not interfere with the static build:

- Place Markdown documentation such as the provided “10 markdown” file under `docs/` (for example, `docs/10.md`).
- Store reusable PHP templates (for example, `php-template`) inside `templates/` and give them descriptive names like `templates/exam-template.php`.

These directories are ignored by the browser runtime but remain part of the repository so you can version the additional resources.

> **Row level security**: Grant the `anon` role permission to read from the `questions` table (e.g., by enabling Row Level Security and adding a `SELECT` policy). Without this policy Supabase will reject the connection attempts made by the frontend.

## Running the App

Because everything is packaged as standard browser scripts, no bundler is required. You can:

- Open `index.html` directly in your browser, or
- Serve the folder through a simple static server (e.g., `python -m http.server 4173` or `npm run serve`).

A network connection is required at runtime so the browser can load the CDN-hosted libraries (`@supabase/supabase-js`, `PapaParse`, `jsPDF`, `html2canvas`, and `dayjs`).

### Browser compatibility

The interface targets evergreen browsers, but it now avoids features such as optional chaining and `Array.prototype.flat` so older Safari builds (e.g. 12.x) can execute the scripts. If you are testing on a particularly old browser and run into issues, try updating to a current release when possible.

## Import Guidelines

- CSV files must contain headers matching the Supabase column names.
- JSON files should follow the format:

  ```json
  {
    "questions": [
      {
        "unique_id": "BIO1130_T5_MCQ_001",
        "question_text": "What is the correct definition of adaptation as a noun?",
        "question_type": "MCQ",
        "difficulty": "Easy",
        "options": {
          "A": "Trait A",
          "B": "Trait B",
          "C": "Trait C",
          "D": "Trait D"
        },
        "correct_answer": "B"
      }
    ]
  }
  ```

  The importer automatically unwraps the root `questions` array if present.

- Large uploads are split into batches of 50 records to minimise request size.

## Exam History Persistence

Exam history lives in the browser’s `localStorage` only—it is not synced with Supabase. Clearing browser storage removes this history.

## Development Notes

- The codebase avoids build tooling to keep setup light. If you prefer a bundler or framework, you can migrate the assets into your preferred environment.
- The UI relies on modern browser APIs (`crypto.randomUUID`, `fetch`) and CDN-delivered libraries. Ensure you test in an up-to-date browser.

## License

This project is provided as part of the Exam Builder engagement and inherits the licensing terms of that project.