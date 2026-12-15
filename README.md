# ClassWatt — Smart Classroom Energy Coach

**Website (Lovable):** https://classwatt-idea-to-insight.lovable.app

Data Science Practical Project (RP09) · Year 2 · First Semester 1448 AH

**Data question:** Is the number of AC hours in a classroom associated with its daily electricity use (kWh), and does this relationship still hold on days with similar outside temperature?

## Files

| File | What it is |
|---|---|
| `ClassWatt_analysis.ipynb` | The analysis notebook (10 steps). Runs top to bottom with *Restart & Run All*. |
| `2_classroom_energy.csv` | Original data (ready dataset no. 2), never edited. |
| `2_classroom_energy_clean.csv` | Cleaned data produced by the notebook. |
| `chart1.png`, `chart2.png`, `chart3_scatter.png` | Charts produced by the notebook. |
| `results.json` | Every number used on the website and poster, written by the notebook. |
| `lovable_prompt_log.md` | The prompts used to build the concept website in Lovable. |

## Main results (from the notebook)

- Median daily electricity use: **18.5 kWh** per classroom-day (n = 79).
- Mean AC use: **4.9 hours** per day (SD 1.5, n = 79).
- AC hours vs daily kWh: **r = 0.90** (n = 78), and **r = 0.86 – 0.93** inside each outside-temperature group, so temperature does not explain the link away.
- Lights left on: **17.6 kWh** vs **17.8 kWh** when not left on — almost no difference.
- Each extra AC hour is associated with about **2.9 kWh** more per day (regression slope).

AC hours **are associated with** daily electricity use; this observational data does not prove that they cause it.

## How to run

1. Open the notebook in Google Colab (File → Upload notebook).
2. Upload `2_classroom_energy.csv` in the Files panel.
3. Runtime → Restart and run all.
