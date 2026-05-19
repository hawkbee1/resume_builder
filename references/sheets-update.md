# Updating the CV Tracking Google Sheet



## Sheet details

- **File ID:** `1hMfR8d4gV5z3AjdCmcXJf2pUEPG8raMg6Ga5vx6nCZw`

- **Sheet name:** Sheet1 (default)

- **Starting status:** `Resume created`



## Column layout (1-indexed)

| Col | Header | Content |

|-----|--------|---------|

| A | Date | ISO format: YYYY-MM-DD |

| B | Job Title | Extracted from job description |

| C | Company | Extracted from job description |

| D | Location | City, Country |

| E | Contract Type | Freelance / CDI / CDD / Mission / etc. |

| F | Language | FR / EN / FR+EN |

| G | Job Description URL / Notes | URL if available, else first 120 chars of description |

| H | Resume File (Drive link) | Full Drive URL of generated .docx |

| I | Status | `Resume created` (user updates later) |

| J | Notes | Top 3 missions selected + brief reason |



## How to append a row



Since the Google Drive MCP does not have a direct "append row" tool for Sheets, use this approach:



1. **Read the current sheet content** to find the last row:

```

Google Drive: read_file_content(fileId="1hMfR8d4gV5z3AjdCmcXJf2pUEPG8raMg6Ga5vx6nCZw")

```



2. **Count existing rows** from the content returned (including the header row).



3. **Reconstruct the full CSV** with the new row appended and **overwrite the file**:

```

Google Drive: create_file(

&#x20; title="CV_Tracking — Romuald Barbe",

&#x20; parentId="1AXB33Xazpq64wG893QDnu5nIJhOLEdKe",

&#x20; contentMimeType="text/csv",

&#x20; textContent=[full CSV with new row]

)

```



⚠️ Warning: `create_file` with an existing title creates a duplicate. To avoid duplicates:

- Read the sheet first

- Use the existing file content as the base

- Append the new row

- Overwrite by uploading with the same title (the user will see two files — tell them to delete the old one, or use file ID to replace if the MCP supports it)



## Notes format for column J

Keep concise — max 150 chars:

```

Top missions: Talao (10/10, Mobile+Flutter), Book d'Oreille (7.5/10, Mobile), Carrefour Banque (5/10, Lead). Borderline: Lykanda.

```



## Status values (for reference — user updates manually)

- `Resume created` — initial status set by the skill

- `Sent` — user updates when CV is sent

- `Interview scheduled` — user updates

- `Rejected` — user updates

- `Offer received` — user updates

- `Accepted` — user updates

