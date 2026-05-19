# Mission Scoring Examples & Edge Cases



## Scoring formula recap



Score = domain_match (0–3) + tech_match (0–3) + role_match (0–2) + sector_match (0–1) + language_match (0–1)

Bonus: +1 if recent (< 3 years), +0.5 if duration > 6 months



Maximum possible score: 10.5



---



## Worked examples



### Job: "Lead Flutter Developer — FinTech startup, Paris, EN work language"



| Mission | Domain | Tech | Role | Sector | Lang | Bonus | Total |

|---------|--------|------|------|--------|------|-------|-------|

| Talao/Altme (Web3 Wallet) | +3 Mobile | +3 Flutter/Dart/Firebase | +2 Lead Dev | +1 FinTech-adjacent | +1 EN team | +1.5 recent+long | **11.5 → cap 10** |

| Lykanda (financial guarantees) | +3 Mobile | +2 Flutter | +1 Dev | +1 Finance | 0 | 0 | **7** |

| Book d'Oreille | +3 Mobile | +2 Flutter | +2 Lead Dev | 0 | 0 | +0.5 long | **7.5** |

| Carrefour Banque | +1 Web | +1 PHP/SQL | +2 Lead | +1 Finance | 0 | 0 | **5** |

| IXIS BI | 0 BI | 0 | 0 Consultant | +1 Finance | 0 | 0 | **1 → omit** |



**Selection:** Talao, Book d'Oreille, Lykanda, Carrefour Banque (for lead experience), SpitzKop (mobile breadth), Wheelio (grouped, EN experience).



---



### Job: "Scrum Master / Agile Coach — large enterprise, FR"



| Mission | Domain | Tech | Role | Sector | Lang | Bonus | Total |

|---------|--------|------|------|--------|------|-------|-------|

| Carrefour Banque (Scrum Master) | +2 Agile | 0 | +2 Scrum Master | 0 | +1 FR | +0.5 long | **5.5** |

| SILOG (Scrum training) | +3 Agile/Coaching | 0 | +2 Trainer/Coach | 0 | +1 FR | 0 | **6** |

| ABN AMRO (27 parallel projects) | +1 Management | 0 | +2 PM | 0 | +1 FR | 0 | **4** |

| Talao/Altme | +1 Agile (Scrum-derived) | 0 | +1 Lead | 0 | +1 EN team | +1.5 | **4.5** |

| CGLLS | 0 | 0 | +1 PM | 0 | +1 FR | +1 long | **3 → borderline** |



**Selection:** SILOG, Carrefour Banque, ABN AMRO, Talao (show Scrum in practice), Adsequor management.



---



### Job: "Business Intelligence Consultant — Finance sector, FR"



| Mission | Domain | Tech | Role | Sector | Lang | Bonus | Total |

|---------|--------|------|------|--------|------|-------|-------|

| CNP Assurances BI | +3 BI | +2 BO | +2 Consultant | +1 Finance | +1 FR | 0 | **9** |

| Société Générale | +3 BI | +2 BO/Oracle | +2 Consultant | +1 Finance | +1 FR | 0 | **9** |

| Crédit Lyonnais (x2) | +3 BI | +2 BO | +2 Consultant | +1 Finance | +1 FR | 0 | **9** (group them) |

| IXIS DWH | +3 BI | +2 BO/Bloomberg | +2 Consultant | +1 Finance | +1 FR | 0 | **9** |

| ACOSS | +3 BI | +2 BO | +2 Consultant | 0 | +1 FR | 0 | **8** |

| CGLLS | +2 BI+Web | +1 BO | +2 PM | 0 | +1 FR | +1 long | **7** |

| Talao | +1 Mobile | 0 | +1 Lead | 0 | +1 EN | +1.5 | **4.5 → include for recency** |



**Selection:** Group all finance BI missions by era. Include Talao last to show adaptability/recency.

Note: For BI jobs, put the BI missions FIRST in the experience section (override antichronological rule when relevance demands it — flag this to the user).



---



## Edge cases and decisions



### Grouping rule in practice

**Wheelio (3 missions, same client, Feb–Jun 2020):**

→ Group as: "Full-Stack Mobile & Web Developer — Wheelio Inc, Vancouver CA (Feb–Jun 2020)"

→ Sub-bullets for each MVP: Wheelio marketplace, Shiny hotel mgmt, Hungrii food delivery

→ Note: "Multiple MVPs interrupted by COVID" — be transparent, shows fast delivery ability



**Crédit Lyonnais (2 missions, same client, 1998–1999 and Feb 2000):**

→ Group as: "Business Intelligence Consultant — Crédit Lyonnais, Paris (1998–2000)"

→ Note separate deliverables in bullets



**CGLLS (1 very long mission with multiple phases):**

→ Keep as one entry with sub-phases noted

→ Emphasize the 20-year relationship as a key achievement



### Recency vs. relevance tradeoff

If the job is Mobile but the last 4 years are already covered by Talao:

→ Add the next best mobile missions (Book d'Oreille, Lykanda) then round out with 1–2 non-mobile missions to show breadth.



### Page length control

If output threatens to exceed 2 pages:

1. First, reduce bullets from 4 to 2 per mission on least-relevant missions

2. Then drop the lowest-scoring mission entirely

3. Never cut the skills section or header

4. Compact the education section to 1 line each if needed



### Always-include missions regardless of score

- **Talao/Altme (2021–present):** Always include — it's the current mission, 4+ years, shows active Flutter expertise

- **Carrefour Banque (2012–2017):** Include whenever leadership or web is relevant — 5-year employee stint shows stability

- **CGLLS (2003–2022):** Include whenever long-term reliability or technical breadth is relevant



### When to reorder experience section (override antichronological)

- BI job → put BI missions first, then note current mobile work

- Scrum/Agile job → put Scrum Master experience first (Carrefour Banque 2016–2017 section + SILOG)

- Always tell the user when you've reordered and why

