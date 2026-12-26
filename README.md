# medical-appointment-no-shows

![Dashboard]<img width="575" height="323" alt="Screenshot 2026-12-26 182303" src="https://github.com/user-attachments/assets/325d481b-5b6c-493a-850a-2624d354ac7e" />

[Download the Power BI file](medical-appointment-no-shows.pbix)

## 1\Project Overview
This is a learning project built with Power BI to explore why patients miss their medical appointments. The goal was to understand who misses appointments the most, which health conditions are involved, and whether SMS reminders appear to help.

**Data source:** [Medical Appointment No Shows (Kaggle)](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
**Tool:** Power BI

## 2\Data Preparation
- Excluded patients under 18, so the analysis covers adults only.
- Cleaned the whole table by removing empty and negative values.
- Created an `Age Group` column (18-30, 31-45, 46-60, 61+).
- Converted `Handicap` (values 0-4) into a binary indicator (0 = none, 1 = at least one), so each appointment is counted once.

## 3\What the Dashboard Shows
- **Total appointments:** 83K, of which 67K were attended and 16K were missed.
- **Attendance rate:** 80.37%, **absence rate:** 19.63%.
- **Health conditions:** counts of hypertension, diabetes and handicap among attended and missed appointments, and by SMS reminder status.
- **Age groups:** the 31-45 group accounts for the largest share of absences (28.75%), and the 61+ group for the smallest (18.42%).

## 4\What I Learned
1- Showing counts and showing rates answer different questions. A large count does not mean a high rate.
2- Using `Sum` on a column like Handicap can mislead if its values are not 0/1, because one appointment can be counted more than once.
3- A chart title must match exactly what the chart displays. For example, a chart showing each group's share of absences is not the same as the absence rate within each group.
4- Cross-filtering between visuals can change what a chart means, so it is worth checking how visuals interact.
5- Data cleaning matters before building visuals: removing empty and negative values and excluding minors changed the numbers I reported.
6- Creating calculated columns with DAX (`SWITCH`, `IF`) to build age groups and a binary Handicap indicator.

## 5\Limitations
- The dashboard is descriptive. It does not prove whether SMS reminders reduce absences.
- Appointments with a long gap between booking and appointment date tend to have more no-shows, which can distort a simple SMS comparison.
- Appointments are counted, not unique patients.

## Author
Created by **Milaf Alharbi**
[LinkedIn](https://www.linkedin.com/in/milaf-alharbi-07248b380)
