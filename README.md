# MeetingMind

**Meeting Notes → Action Items Converter**

Paste messy meeting notes or a transcript. Get back a clean summary, action items with owners and deadlines, decisions, and open questions — formatted and ready to share.

Built for hackathon judges: one paste, one API call, structured output.

---

## Demo

1. Open [http://localhost:3000](http://localhost:3000)
2. Paste notes, **upload a PDF**, or click **Try sample**
3. Click **Convert** (PDF uploads auto-convert after text extraction)
4. Click **Export** to download Markdown

---

## What it does

MeetingMind takes raw, disorganized meeting notes and turns them into:

| Section | Description |
|---------|-------------|
| **Summary** | 2–3 sentence overview of the meeting |
| **Action items** | Tasks with owner, deadline, and priority (high / med / low) |
| **Decisions** | Agreements the team reached |
| **Open items** | Unresolved questions and blockers |

No templates. No manual tagging. No structured input required.

**PDF upload:** Drop or select a text-based PDF (meeting transcript, exported notes). The app extracts the text locally, then sends it to the AI — same output as pasted notes.

> **Note:** Scanned PDFs (photos of pages) won't work — they need OCR. Use a digital/text PDF or paste manually.

---

## API key — do you need a new one?

**No.** Your existing Featherless API key is all you need.

| Step | What handles it | API key needed? |
|------|-----------------|-----------------|
| PDF text extraction | Your app (server-side, `unpdf`) | No |
| Summary & action items | Featherless / DeepSeek (text API) | Yes — same key |

Featherless only receives **plain text**, not the PDF file. PDF reading happens on your server before the AI call.

---

## Tech stack

- **Frontend:** Next.js 15, React 19, Tailwind CSS
- **AI:** DeepSeek V3 via [Featherless AI](https://featherless.ai) (OpenAI-compatible API)
- **PDF parsing:** `unpdf` (server-side text extraction)
- **Architecture:** Separate routes for PDF extraction and AI processing, server-side key handling, JSON validation

---

## Setup

### Prerequisites

- Node.js 18+
- A [Featherless AI](https://featherless.ai) API key

### Install & run

```bash
npm install
cp .env.example .env.local
# Add your FEATHERLESS_API_KEY to .env.local
npm run dev
```

Open **http://localhost:3000** (port is fixed to 3000).

### Production build

```bash
npm run build
npm start
```

---

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `FEATHERLESS_API_KEY` | Yes | API key from [featherless.ai/account/api-keys](https://featherless.ai/account/api-keys) |

---

## Project structure

```
app/
  api/
    extract-pdf/route.ts  # PDF upload → text extraction
    process/route.ts      # POST endpoint — validates input, calls AI
  page.tsx                # Main two-panel UI
  layout.tsx              # Fonts & metadata
components/
  InputPanel.tsx          # Raw notes textarea + Convert button
  OutputPanel.tsx         # Structured results display
  PriorityBadge.tsx       # Priority indicator
hooks/
  useMeetingProcessor.ts  # Client state & API fetch logic
lib/
  ai/
    featherless.ts        # Featherless API client
    prompts.ts            # System prompt
    parse-response.ts     # JSON extraction & validation
  pdf/
    extract-text.ts       # PDF → plain text
  constants.ts            # App config & sample data
  export.ts               # Markdown export
  types.ts                # TypeScript interfaces
```

---

## API

### `POST /api/extract-pdf`

**Request:** `multipart/form-data` with field `pdf` (max 10 MB)

**Response:**
```json
{ "text": "...", "fileName": "meeting-notes.pdf" }
```

### `POST /api/process`

**Request:**
```json
{ "notes": "sarah will finish the deck by friday..." }
```

**Response:**
```json
{
  "result": {
    "summary": "...",
    "actionItems": [
      { "task": "...", "owner": "Sarah", "deadline": "friday", "priority": "medium" }
    ],
    "decisions": ["..."],
    "unresolved": ["..."]
  }
}
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `localhost:3000` won't load | Stop other dev servers: close extra terminals running `npm run dev`, then restart |
| Port already in use | Run `npx kill-port 3000` or close the process using port 3000 |
| API key error | Check `FEATHERLESS_API_KEY` in `.env.local` and restart the dev server |
| Empty or broken output | Click Convert again — AI responses can occasionally need a retry |

---

## License

MIT
