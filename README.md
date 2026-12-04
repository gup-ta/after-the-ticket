# After the Ticket: What Happens Next in Washington, D.C.

**Anupam Gupta**  
MATH 014 — Introduction to Data Science | Howard University | Fall 2026

## Overview

A parking ticket tells us how much a driver is charged, but not necessarily how much the city collects. This project explores what happens after a parking citation is issued in Washington, D.C., using September 2026 parking violation records.

The analysis examines how recorded payments differ by fine amount, late penalties, violation type, time of issue and geographic location. It uses exploratory data analysis (EDA), descriptive statistics and static and interactive visualizations rather than predictive modeling.

## Research questions

1. How much was paid above the original fines compared with late penalties charged, and how does recorded payment vary with ticket age?
2. At identical fine amounts, do paperwork and other violations have different payment rates?
3. Are nighttime citations less likely to have recorded payments, even within the same violation type?
4. Do higher fine amounts correspond to higher average recorded collections per ticket?
5. Do geographic differences in payment persist after accounting for the local mix of violation types?

## Dataset

- **Source:** [Parking Violations Issued in September 2026 — Open Data DC](https://catalog.data.gov/dataset/parking-violations-issued-in-september-2026)
- **Coverage:** September 1–30, 2026, Washington, D.C.
- **Original dataset:** 89,078 records and 31 columns
- **Cleaned dataset:** 89,078 records and 28 columns
- **Download date:** October 29, 2026
- **Accessed for analysis:** December 3, 2026
- **Recorded GIS modification date:** October 16, 2026

Payment comparisons primarily use 37,508 positive-fine citations issued September 1–14 to reduce differences in ticket age. October 16 is used as the assumed snapshot date. Full-month records are retained for data exploration and ticket-age analysis.

## Key findings

| Topic | Finding |
| --- | --- |
| Late penalties | $42,675 was paid above original fines on penalized tickets, compared with $1,143,390 in recorded late charges (3.73%). This is a proxy for penalty recovery, not an itemized collection rate. |
| Ticket age | Recorded payment rates were 24.88% for 16-day-old tickets and 45.68% for 45-day-old tickets. These are different groups of citations. |
| Violation type | At a $100 fine, 43.60% of other violations had recorded payments, compared with 21.25% of paperwork violations. |
| Time of issue | Daytime citations had a 44.6% payment rate, compared with 22.9% at night. |
| Fine amount | Average recorded payment per ticket was $45.46 for $100 fines and $47.38 for $250 fines among the selected other-violation groups. |
| Geography | Payment rates ranged from 50.5% in the far west to 17.3% in the far east. Geographic differences remained after descriptively accounting for violation mix. |

The notebook also explores residential permit offence categories and dismissal rates across issuing agencies.

## Project files

| File | Description |
| --- | --- |
| [anupam_gupta_final_project.ipynb](anupam_gupta_final_project.ipynb) | Complete analysis, code, visualizations and interpretations |
| [anupam_gupta_final_project.html](anupam_gupta_final_project.html) | Rendered notebook for viewing in a browser |
| [anupam_gupta_final_project.csv](anupam_gupta_final_project.csv) | Cleaned analysis dataset |
| [anupam_gupta_final_project_report.pdf](anupam_gupta_final_project_report.pdf) | Written final project report |
| [anupam_gupta_ppt.pptx](anupam_gupta_ppt.pptx) | Final project presentation |
| [Parking_Violations_Issued_in_September_2026.csv](Parking_Violations_Issued_in_September_2026.csv) | Original dataset required to reproduce the analysis |

## Reproducing the analysis

Python libraries used: pandas, NumPy, Matplotlib, Seaborn and Plotly Express.

1. Clone or download this repository and open its folder in a terminal.
2. Install the required libraries:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn "plotly>=5.24" notebook
   ```

3. Keep the original CSV in the same directory as the notebook.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `anupam_gupta_final_project.ipynb` and run all cells from top to bottom. The notebook exports the cleaned CSV.

Interactive maps may require an internet connection to display their basemaps. To view the HTML notebook locally, download the file and open it in a browser; GitHub's file preview may not render interactive charts.

## Limitations

The analysis represents one month of citations and a single recorded snapshot. A ticket with no recorded payment may later be paid, contested or dismissed. Payments are not itemized by charge, and a recorded payment does not necessarily mean the ticket has been paid in full. Missing coordinates affect geographic comparisons, and citation locations do not identify drivers' residences. The findings describe associations rather than causal effects.

## Acknowledgments

I would like to thank Dr. Meenakshi Nerolu, my MATH 014 professor at Howard University, for teaching me the data analysis and visualization skills applied in this project. I also thank Open Data DC for providing the dataset.

## Project Contributor

Anupam Gupta: Data cleaning, exploratory data analysis,
statistical comparisons, visualization, interpretation,
and preparation of the final report and presentation.
