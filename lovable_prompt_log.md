# Lovable prompt log — ClassWatt concept website

Project: Data Science Practical Project (RP09), 1448 AH
Tool: Lovable (lovable.dev)
Rule we followed: every number and sentence was copied from the notebook (`results.json` and Step 10). Lovable was used for the interface only — it was told not to invent or change any number.

## Prompt 1 — Build the whole website (15 Dec 2026)

**Message typed in Lovable:**

> Build the ClassWatt concept website exactly as described in the attached file (4 pages: Idea, Data, Results, Conclusion). Copy every number and sentence exactly; do not invent or change any numbers.

**Attached brief (full text):**

```text
Build an informative concept website for an idea called "ClassWatt — Smart Classroom Energy Coach": a low-cost sensor in each classroom that tracks AC hours, lights and electricity (kWh) and shows school staff which rooms waste energy. I want 4 pages with a top navigation bar: Idea, Data, Results, Conclusion. Use calm colours (white background, deep blue #1E3A8A, soft green #10B981 accents), clear fonts, rounded cards, and make it work on mobile. Copy every number and sentence below EXACTLY as written. Do not invent, round or change any number, and do not add any other statistics.

PAGE 1 — Idea (home page)
- Title: ClassWatt — Smart Classroom Energy Coach
- Subtitle: Data Science Practical Project (RP09) · Year 2 · First Semester 1448 AH
- Box "The problem": Classrooms use a lot of electricity every day, but nobody at school can see which rooms waste energy or why. Lights and air-conditioning (AC) are often left running.
- Box "Target user": The school's facilities / operations staff, and student "energy ambassadors".
- Box "Our idea": A low-cost sensor in each classroom (ESP32 + current clamp + light and motion sensors) sends AC hours, lights status and kWh to a simple dashboard. It flags rooms that run the AC for long hours and ranks classes in a weekly "greenest class" challenge.
- Highlighted box "Data question": Is the number of AC hours in a classroom associated with its daily electricity use (kWh), and does this relationship still hold on days with similar outside temperature?
- Box "Why it is innovative": Schools usually only see one electricity bill for the whole building. ClassWatt measures each classroom separately, links energy to AC time, and turns saving energy into a weekly student challenge.
- Footer on every page: Group: Eyas Hatem Alghamdi

PAGE 2 — Data
- Section "Source": Ready dataset no. 2 "Classroom energy use" from the course file "Data Science Project Data" (RP09), first semester 1448 AH. Each row is one classroom on one school day. The file has no date column.
- Section "Sample" as 3 small cards: "82 rows in the original file" · "80 rows after removing 2 duplicates" · "20 classrooms (R01–R20) from one school". Under them: Population: all classroom-days in this school during the hot months. We can generalise only to classrooms in this school on hot days — not to winter, other schools, labs or offices.
- Table titled "Data dictionary" with columns Column, Type, Unit, Description and these rows:
  record_id | integer | — | Row number of the reading (not a person)
  room | text | — | Classroom code, R01–R20
  floor | integer | floor number | Floor of the classroom (1–3)
  window_side | category | — | Side the windows face (north / south / east / west)
  students_in_room | number | students | Number of students in the room that day
  outside_temp_c | number | °C | Outside air temperature that day
  ac_hours | number | hours/day | Hours the air-conditioner was running
  lights_left_on | category | yes / no | Were the lights left on after the room was empty?
  daily_kwh | number | kWh/day | Electricity used by the classroom that day
- Box with a lock icon titled "Privacy": The data is about rooms, not students. There are no names, student IDs, phone numbers or photos, so no column identifies a person.
- Box titled "Who is missing (possible bias)": Only 20 classrooms from one school (no labs, gym, library or offices). No dates, and temperatures of 28–54 °C mean hot months only. No data on AC unit age or room size. window_side changes for the same room, so it may be recorded carelessly.
- Table titled "Cleaning log" with columns Rule, Reason, Rows:
  Remove exact duplicate rows | The same reading was entered twice | 2
  lights_left_on written 7 ways → Yes / No | Same answer would split into many groups | 5
  ac_hours = 26 → missing (row kept) | Impossible: a day has 24 hours | 1
  daily_kwh = −4.0 → missing (row kept) | Impossible: electricity use cannot be negative | 1
  Missing values left empty | Filling them would invent data | 8
  outside_temp_c ≥ 50 °C flagged, kept | Rare, maybe a sensor error — results shown with and without | 3

PAGE 3 — Results
- 4 number cards, each with the sentence under it exactly as written:
  1) "18.5 kWh" — Median daily electricity use per classroom (n = 79). We use the median because a few very low days pull the mean (17.7 kWh) down.
  2) "4.9 hours" — Mean AC running time per day (SD 1.5 hours, n = 79). AC hours are almost symmetric, so the mean is a fair summary.
  3) "r = 0.90" — AC hours and daily kWh have a strong positive relationship (n = 78 classroom-days).
  4) "+2.9 kWh" — Each extra hour of AC is associated with about 2.9 kWh more electricity per classroom per day (regression slope).
- Image 1: https://raw.githubusercontent.com/schoolprojects23/ClassWatt-data-project/main/chart1.png with caption: Chart 1 — Distribution of daily electricity use per classroom. n = 79 classroom-days, 20 rooms. Source: RP09 training dataset no. 2 (Classroom energy use), 1448 AH.
- Image 2: https://raw.githubusercontent.com/schoolprojects23/ClassWatt-data-project/main/chart2.png with caption: Chart 2 — Mean daily electricity: lights left on 17.6 kWh (n = 24) vs not left on 17.8 kWh (n = 55). Almost no difference, so ClassWatt should focus on the AC, not only on lights. Source: RP09 training dataset no. 2.
- Section "The relationship" with image 3: https://raw.githubusercontent.com/schoolprojects23/ClassWatt-data-project/main/chart3_scatter.png and caption: Chart 3 — AC hours vs daily kWh, coloured by outside temperature group. n = 78 classroom-days with both values. Source: RP09 training dataset no. 2.
- Section "Testing a confounder: outside temperature" with a small table (columns: Temperature group, n, r inside the group):
  Below 35 °C | 19 | 0.93
  35–40 °C | 29 | 0.86
  40 °C and above | 26 | 0.92
  Text under it: Hot days do have more AC hours, but inside each temperature group the relationship stays strong (r = 0.86 to 0.93), so outside temperature does not explain the link away. Without the 3 unusual-temperature days r = 0.89; before cleaning, two impossible values pulled r down to 0.49.
- Note in italics: AC hours are associated with daily electricity use. We do not say AC hours cause it, because this is observational data, not a randomised experiment.

PAGE 4 — Conclusion
Three boxes side by side:
- "Claim": In this school, classrooms that run the AC for more hours use more electricity, even when we compare days with similar outside temperature; leaving the lights on made almost no difference.
- "Evidence": r = 0.90 between AC hours and daily kWh (n = 78 classroom-days), and r stays between 0.86 and 0.93 inside each temperature group; each extra AC hour is associated with about 2.9 kWh more per day; mean use was 17.6 kWh with lights left on vs 17.8 kWh without.
- "Limitations": One school, 20 rooms and hot months only, no dates, and no data on AC age or room size, so this is an association, not proof of cause, and it may not apply to other schools or to winter.
Under the boxes: a button "View the analysis notebook on GitHub" linking to https://github.com/schoolprojects23/ClassWatt-data-project.
```

Charts were not generated by Lovable: the three images are the notebook's own `chart1.png`, `chart2.png` and `chart3_scatter.png`, loaded from the GitHub repository.
