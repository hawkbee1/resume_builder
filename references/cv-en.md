---

name: resume-generator

description: >

&#x20; Generates a tailored, professional resume (.docx) for Romuald Barbe by matching his mission

&#x20; history against a job or contract description. Use this skill whenever the user provides a job

&#x20; posting, contract description, mission brief, or any text describing a role they want to apply

&#x20; for — even if they don't explicitly say "generate a resume". Triggers include: "make me a CV

&#x20; for this", "generate a resume", "here's a job description", "I want to apply for this", "create

&#x20; a resume in French/English", or any paste of a job posting. Also triggers for "update my CV for

&#x20; this mission". Always use this skill when there's a job description involved, even if the request

&#x20; is phrased casually.

compatibility: "Requires Google Drive MCP (read_file_content, create_file, download_file_content), bash_tool, create_file, present_files. Also requires the docx skill."

---



# Resume Generator — Romuald Barbe



Generates a tailored `.docx` resume by reading Romuald's master data from Google Drive,

selecting and ranking the most relevant missions, and producing a locale-appropriate document.



---



## Step 0 — Read the DOCX skill first



Before writing any code, read the docx SKILL.md:

```

view /mnt/skills/public/docx/SKILL.md

```

This is mandatory. The skill contains critical rules for images, tables, bullets, and page sizes

that will break the output if ignored.



---



## Step 1 — Detect language and parse the job description



Determine the output language:

- If the user specifies FR or EN → use that

- Otherwise, detect from the job description language

- Default to FR if ambiguous



Extract from the job description:

- **Job title** (for the tracking sheet and filename)

- **Company name**

- **Location / country**

- **Contract type** (freelance, CDI, CDD, etc.)

- **Key required skills** (technologies, methodologies, domains)

- **Key required domains** (Mobile, Web, BI, Agile, Finance, etc.)

- **Seniority level** (junior / senior / expert / lead)

- **Language of work** (FR / EN / FR+EN)



---



## Step 2 — Fetch source data from Google Drive



Fetch both documents in parallel:



**Master Missions doc** (file ID: `1mS95uuqcaI21QGHfBhf_APyqCK1p6TfC8UHaO03R2b0`):

```

Google Drive: read_file_content(fileId="1mS95uuqcaI21QGHfBhf_APyqCK1p6TfC8UHaO03R2b0")

```



**Personal Data doc** (file ID: `1P4kge-Kbs0PD-stzYw7x-5lm6eyKpsfojTywLH_Oecs`):

```

Google Drive: read_file_content(fileId="1P4kge-Kbs0PD-stzYw7x-5lm6eyKpsfojTywLH_Oecs")

```



Then download the photo for embedding in FR resumes:

**Photo** (file ID: `1J53-vunDOzJwL09HyZZb_M45Qx-la-NZ`):

```

Google Drive: download_file_content(fileId="1J53-vunDOzJwL09HyZZb_M45Qx-la-NZ")

```



---



## Step 3 — Score and select missions



For each mission in the master doc, compute a relevance score (0–10):



| Signal | Points |

|--------|--------|

| Domain exact match (e.g., job wants Mobile, mission is Mobile) | +3 |

| Technology match (each matching tech) | +1 (max 3) |

| Role type match (Lead Dev, Consultant, etc.) | +2 |

| Sector/industry match (Finance, Health, Public...) | +1 |

| Language of work match | +1 |

| Mission is recent (< 3 years) | +1 bonus |

| Mission duration > 6 months | +0.5 bonus |



**Selection rules:**

- Always include the top 6–8 missions by score (score ≥ 4)

- Always include the current/most recent mission (Talao/Altme) regardless of score

- Never exceed 2 pages total (FR) or 2 pages (EN)

- For missions scored < 3, omit entirely

- For missions scored 3–4, include only if they add domain or tech diversity



**Grouping rule:**

If 2+ missions share the same client AND are within 6 months of each other, group them under

one entry with sub-bullets (e.g., the three Wheelio missions).



Read `references/scoring-examples.md` for worked examples and edge cases.



---



## Step 4 — Rewrite mission bullets for the target job



For each selected mission, rewrite the description to:

- Lead with the most relevant achievement for THIS job

- Use action verbs appropriate to the locale (see references below)

- Emphasize technologies/skills mentioned in the job description

- Keep to 2–4 bullet points per mission (never full paragraphs)

- Quantify wherever possible (use existing numbers from the master doc)



**Tone rules by locale:**

- **FR:** Third-person implicit ("Développement de...", "Conception et réalisation...")

- **EN:** First-person active ("Led development of...", "Designed and built...")



---



## Step 5 — Build the resume structure



Read the locale reference file before generating:

- **French CV:** `references/cv-fr.md`

- **English CV:** `references/cv-en.md`



These files define exact section order, labels, formatting conventions, and what personal

data to include or exclude.



---



## Step 6 — Generate the .docx file



Use the `docx` npm library (per the docx SKILL.md). Key requirements:



**Layout:**

- A4 page size (11906 × 16838 DXA) — standard for FR and EN/EU resumes

- Margins: 18mm top/bottom, 15mm left/right (compact but readable)

- Two-column header: photo + name/title on left, contact details on right (FR only)

- Single column for body content



**Typography:**

- Font: Calibri (professional, universal)

- Name: 20pt bold

- Section headers: 11pt bold, uppercase, with a colored bottom border (color: `2C5F8A`)

- Body text: 10pt

- Dates/locations: 10pt, italic, right-aligned



**Photo (FR only):**

- Download the photo base64 from Drive (Step 2)

- Embed as ImageRun, 3cm × 3cm, positioned in the header table

- If photo download fails, leave a placeholder comment in the doc and continue



**Color scheme:**

- Accent color: `2C5F8A` (dark blue — professional, neutral)

- Section header background: `EBF2FA` (very light blue)

- Body text: `1A1A1A`



**Install and run:**

```bash

npm install -g docx

node /home/claude/resume-generator/scripts/generate.js

```



Save output to `/home/claude/output/` first, then upload to Drive.



---



## Step 7 — Upload to Google Drive and update tracking sheet



**Upload the generated .docx:**

```

Google Drive: create_file(

&#x20; title="CV_[LastName]_[JobTitle]_[YYYY-MM-DD].docx",

&#x20; parentId="1AXB33Xazpq64wG893QDnu5nIJhOLEdKe",

&#x20; contentMimeType="application/vnd.openxmlformats-officedocument.wordprocessingml.document",

&#x20; base64Content=[base64 of the docx]

)

```



Filename convention: `CV_Barbe_LeadDev_Flutter_2026-05-19.docx`



**Update the tracking sheet** (file ID: `1hMfR8d4gV5z3AjdCmcXJf2pUEPG8raMg6Ga5vx6nCZw`):

Add a new row with:

- Date (today)

- Job title (extracted in Step 1)

- Company

- Location

- Contract type

- Language (FR/EN)

- Job description URL or first 100 chars of description

- Drive link to the generated .docx

- Status: `Resume created`

- Notes: list of top 3 missions selected and why



Read `references/sheets-update.md` for the exact approach to appending a row to the Google Sheet.



---



## Step 8 — Present to the user



1. Present the .docx file with `present_files`

2. Show a brief summary:

&#x20;  - Missions selected (with scores)

&#x20;  - Any missions that were borderline (score 3–4) that they might want to add manually

&#x20;  - Reminder to upload their photo if it's not yet a proper headshot

3. Mention the tracking sheet was updated



---



## Reference files



| File | When to read |

|------|-------------|

| `references/cv-fr.md` | Always for FR output — section order, labels, conventions |

| `references/cv-en.md` | Always for EN output — section order, labels, conventions |

| `references/scoring-examples.md` | If mission scoring is ambiguous or you need calibration |

| `references/sheets-update.md` | When updating the tracking Google Sheet |



---



## Error handling



| Problem | Action |

|---------|--------|

| Photo download fails | Embed placeholder, note in doc comment, continue |

| A mission has missing fields | Use what's available; don't hallucinate data |

| Job description is very short | Ask the user for more context before scoring |

| Output exceeds 2 pages | Drop lowest-scoring missions until it fits |

| Drive upload fails | Save locally and present with present_files, tell user to upload manually |

