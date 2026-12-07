# Project notes - Part I (not part of the submission)

These notes hold the background that is too detailed for the notebook. The submission itself is only the two files in `submission/`:

- `part1.ipynb` - the notebook (run it once with "Restart and Run All" and save before zipping)
- `consumption.csv` - the dataset, created by the last cell of the notebook

To submit: zip the contents of the `submission` folder and upload it to Ilias.


## 1. Sources in detail

### Yearly total - Hochschule Fulda

Sustainability report 2023 (DNK), page 36:
https://www.hs-fulda.de/fileadmin/user_upload/Unsere_Hochschule/Nachhaltigkeit/Dokumente/Nachhaltigkeitsbericht/DNK_2023_Hochschule_Fulda_2024_11_18.pdf

What the report says (German, quoted):

- "Die HFD hat im Jahr 2023 etwa 3.542 MWh Strom verbraucht (2022: 3.543 MWh)."
- "Der spezifische Stromverbrauch lag bei: ... 408 kWh/Studierenden (2022: 395 kWh/Studierenden)"

Be careful: the same page also lists "394 kWh/Studierenden". That number belongs to the heating fuel (Brennstoffverbrauch), not to electricity. A first draft of our notebook used 394 by mistake. The correct electricity value is 408.

Fulda had 8,676 students in the winter semester 2023/24 (page 4 of the report). Only 0.65 % of its electricity came from its own solar panels, so 408 kWh is almost all purchased electricity.

### Number of students at HS Albstadt-Sigmaringen

Published numbers differ: about 2,600 (2025, Hochschulkompass / coursemap.org), about 2,800 (other sites) and "knapp 3100" (Stuttgarter Zeitung). We used 3,000 as a round middle value. It is one line in the notebook (`STUDENTS`), so it is easy to change.

- https://www.coursemap.org/university/de-hochschule-albstadt-sigmaringen
- https://www.stuttgarter-zeitung.de/lokales/baden-wuerttemberg/deutschlandweites-hochschulranking-albstadt-sigmaringen-auf-platz-1-wie-der-underdog-alle-grossen-unis-schlaegt-78859182.html

### Daily profile - Hochschule Emden/Leer

Bachelor thesis, Hochschule Emden/Leer (2022):
https://www.hs-emden-leer.de/fileadmin/user_upload/fbt/Labore/FB_EI_Labor_Regenerative_Energien/Dokumente/2022_BA_Kraudelt.pdf

- Data: total electricity consumption of the campus, measured every 15 minutes, November 2019 to August 2021 (page 32).
- Figure 5.3 (page 32): average total consumption over a day for the lecture period, the lecture-free period and weekends.
- Quote: "Hier ist gut die Grundlast zu erkennen, die an der Hochschule annaehernd durchgaengig abgerufen wird und bei etwa 150 kW liegt. An Wochenenden steigt die Last im Tagesverlauf kaum an. An Tagen innerhalb der vorlesungsfreien Zeit steigt sie zwar an, jedoch erreicht sie nur ein deutlich niedrigeres Niveau als in der Vorlesungszeit."
- The thesis also says a year has 28 weeks with lectures.

How we read the values: we zoomed into Figure 5.3 and read the curve at the middle of every hour, rounded to 5 kW. They are read from a chart, so they are not exact. That does not matter much, because we only use the shape (the ratios between hours) and scale everything to the Fulda total.

| Hour | 0-4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Lecture weekday (kW) | 160 | 190 | 205 | 230 | 285 | 340 | 365 | 380 | 370 | 360 | 355 | 340 | 310 | 285 | 250 | 225 | 190 | 175 | 170 | 165 |
| Lecture-free weekday (kW) | 150 | 165 | 175 | 190 | 215 | 235 | 250 | 255 | 250 | 250 | 240 | 235 | 220 | 200 | 180 | 170 | 155 | 155 | 150 | 150 |
| Weekend (kW) | 155 | 155 | 155 | 155 | 155 | 160 | 160 | 160 | 160 | 160 | 160 | 155 | 155 | 155 | 155 | 155 | 155 | 155 | 155 | 155 |

About COVID-19: the measurements run from November 2019 to August 2021, so they include semesters with online teaching. The author dealt with this:
- Page 32: for the lecture curve only days with lectures on campus were used, "an denen Vorlesungen an der Hochschule stattfanden, also an denen eine grosse Menge an Studenten Strom an der Hochschule benoetigten".
- Page 54: "Zwar wurde versucht, die Datengrundlage von diesen Einfluessen zu bereinigen, daraus resultierte jedoch eine Verkleinerung der zugrundeliegenden Datenmenge" (they tried to remove the COVID-19 effects, which made the data set smaller).
So the lecture-day curve should show normal in-person days. The night and weekend levels (servers, ventilation, labs) do not depend on online teaching anyway. Some uncertainty remains because fewer days were left. We did not find a published university load profile measured only before 2020.

### Semester dates 2024 - HS Albstadt-Sigmaringen

| Date | Source |
|---|---|
| Summer semester lectures start 18.03.2024 | HSAS timetable SoSe 2024: "Vorlesungsbeginn: 18.03.2024" - https://www.hs-albsig.de/fileadmin/user_upload/hsas/01_studienangebot/bachelor/bwl/downloads/formulare/Vorlesungsplaene/SoSe24/Vorlesungsplan_SoSe_24_BSM_Stand_27_02_2024.pdf |
| Summer semester lectures end 06.07.2024 | Stuttgarter Zeitung, 17.09.2024 - https://www.stuttgarter-zeitung.de/lokales/baden-wuerttemberg/semesterferien-bw-vorlesungszeit-78950977.html |
| Winter semester 2024/25 lectures start 30.09.2024 | Same Stuttgarter Zeitung article |
| Winter semester 2023/24 lectures until 02.02.2024 | Assumption (not found) |
| Christmas break until 07.01.2024 and from 21.12.2024 | Assumption (not found) |

The official plans for 2024 are no longer on the HSAS website (https://www.hs-albsig.de/studieninfos/im-studium/studentische-abteilung/semestertermine/ only shows the current semesters). If you can get the official 2023/24 plan from HisInOne, update `LECTURE_PERIODS` in the notebook.

### Public holidays in Baden-Wuerttemberg 2024

01.01. New Year, 06.01. Epiphany (Saturday), 29.03. Good Friday, 01.04. Easter Monday, 01.05. Labour Day, 09.05. Ascension Day, 20.05. Whit Monday, 30.05. Corpus Christi, 03.10. German Unity Day, 01.11. All Saints' Day, 25.12. and 26.12. Christmas.

Result in the notebook: 152 lecture weekdays, 99 lecture-free weekdays, 115 weekend days or holidays (= 366 days).


## 2. Questions and longer answers

**Which numbers come from a source and which are our own?**
From sources: 408 kWh per student (Fulda), the hourly profile shape (Emden/Leer), the semester start and end dates that are marked above, the public holidays. Our own: 3,000 students (rounded), the assumed semester dates, the season factors (+10 % November to February, +5 % March and October), the noise of +/- 5 %, the seed 42.

**Why is the night about 40 % of the midday peak? Don't people switch things off?**
Lights with motion sensors do switch off. But lighting is only a small part of the night load. Servers and the network, lab equipment (fridges, freezers, fume hoods), ventilation, heating pumps, emergency lighting and devices in standby run 24 hours. In Emden/Leer the load never drops below about 150 kW, while the peak is about 380 kW.

**Why is the weekend almost flat?**
The measurements show it. A first draft used 50 % of a lecture day for weekend daytime, which was too high.

**Why public holidays and semester dates, not only one of them?**
On public holidays the whole university is closed, so the day looks like a Sunday. Outside the lecture period the buildings are open, but there are fewer people. These are two different situations, and the measurements show different profiles for them.

**How are the seasons modelled?**
In winter a university uses more electricity: lights are on longer because it gets dark earlier, and electric heaters and heating pumps run more. We use one factor per month: +10 % from November to February, +5 % in March and October, no change from April to September. These numbers are our own assumption.
We looked for published monthly electricity data of a university and found none. Because everything is scaled to the yearly total, the factors do not change the total, they only move consumption from summer to winter (winter months about +5 %, summer months about -4 %).
An earlier version calculated sunrise and sunset for Albstadt and only added extra lighting in dark working hours. It was more work, ignored heaters and gave almost no effect (about 1 %), so we replaced it with the simple monthly factor.
Not included: cooling on hot summer days. To change the season, edit `SEASON_FACTOR` in the notebook.

**Why multiply by the noise instead of adding it?**
So that the change is a percentage: 5 % of a night hour is smaller than 5 % of a midday hour, like in real data. A factor between 0.95 and 1.05 can also never make a value negative.

**What about 29.02.2024?**
It was a Thursday, not a holiday, and between the two semesters. It gets the lecture-free weekday profile and has all 24 hours in the data.

**Why is the BDEW standard load profile not used?**
It is made for businesses (shops, offices), not for universities. Measurements from a real university are a better source.

**What is `DE_2024_15_minute.csv` for?**
It is the carbon intensity of the German grid (gCO2eq/kWh, every 15 minutes, in UTC). It is not needed for Part I. In Part II it can be combined with our consumption to calculate Scope 2 emissions. Our timestamps are local time without daylight saving time, so they have to be aligned before joining.


## 3. Checklist against the project description

- [x] CSV with the columns `timestamp` and `consumption_kwh`, named `consumption.csv`
- [x] Every hour of 2024, 8,784 rows, no gaps, no duplicates, no missing values
- [x] One notebook `part1.ipynb` that runs from start to end and creates the CSV at the end
- [x] Explanation of every decision and the sources
- [x] Iterations with the reason for each change (versions 1 to 6, each with a plot)
- [x] Team contributions described
- [ ] Run "Restart and Run All" once more and save, then zip the `submission` folder

Things we avoided that cost points in an older project we looked at: cells that crash when run from the top, a different file name than `consumption.csv`, a semicolon instead of a comma as separator, a different date format, and numbers without any source.
