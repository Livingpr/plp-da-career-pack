# Interview Preparation

## Technical questions

**1. Explain a LEFT JOIN.**
A LEFT JOIN returns every row from the left table and the matching rows from the right table. Where there is no match, the right-hand columns are NULL. I use it when I must keep every record on one side, for example to list all users including those with no deals, then test `WHERE deals.id IS NULL` to find users who never transacted. An INNER JOIN would silently drop them. In my capstone, I used a LEFT JOIN from users to first-funded deals to measure activation, so users who never activated stayed in the denominator.

**2. How do you handle missing data?**
First I ask why it is missing, because that decides the treatment. I count it, then choose to drop, impute or flag, and I document the choice. I flag before I fill, so the fact that data was missing is not lost. In my capstone, missing county values were set to "Unknown" and flagged, and invalid amounts were set to missing and excluded from KES totals rather than guessed.

**3. Mean versus median?**
The mean uses every value, so a few large values pull it up. The median is the middle value and is robust to extremes. For skewed data such as money or waiting times, I lead with the median. In my capstone the mean deal was above the median, so I reported typical values as medians.

**4. What does a p-value mean?**
It is the probability of seeing a difference at least this large if there were truly no difference. A small p-value (below 0.05) gives grounds to reject the "no difference" assumption. It does not give the size or importance of the effect, so I also report the lift and a 95% confidence interval. In my capstone, the reminder test gave p = P_VALUE and a lift of LIFT points, which I then converted into KES.

**5. How would you investigate a sudden drop in sales?**
(1) Confirm it is real: check data freshness and whether the last period is incomplete, because partial periods cause false alarms. (2) Pin down when it started and compare with the same period last year. (3) Break it down by branch, product, channel and customer segment to find where the drop is concentrated. (4) Check for events: a stock-out, a price change, a campaign ending, a tracking bug or a holiday. (5) Quantify the impact and report the likely cause with a confidence level, plus a recommendation.

## Behavioural questions (STAR). Write these in your own words.

**Story 1: a problem I solved under pressure.**
- **Situation:**In my Week 3 data cleaning assignment, I was building the data generators and notebooks by pasting very long code blocks into the Linux terminal. The paste got scrambled. My generate_data.py file stopped part-way and was followed by fragments of other commands, and my practice notebook was cut off after its first section. The notebook then failed with a FileNotFoundError, and I was getting confusing syntax errors.
- **Task:** I had to find out whether the data or the code was at fault, and get both files rebuilt correctly before the weekly deadline, without guessing.
- **Action:** I read the error output carefully instead of retrying the same command. The data files existed, but the source file was corrupted, so the problem was the paste and not the logic. I changed my method: I wrote each large file in a proper code editor instead of the terminal, and after every file I ran a syntax check and a line count before moving on. I also confirmed the regenerated data matched what I expected.
- **Result:** All three data files came back with the expected sizes (1,001, 21 and 613 lines), both notebooks ran from top to bottom, and I submitted on time. Since then, I verify every generated file with a syntax check before running anything that depends on it.

**Story 2: feedback I acted on.**
- **Situation:** My Week 4 EDA assignment scored 48 out of 100. The reviewer said my student-performance notebook stopped after the bivariate analysis, with no multivariate section, trend line, findings or recommendations, and that the repository had no requirements.txt. I was confident I had done that work, so the feedback surprised me.
- **Task:** I had to work out whether the reviewer was wrong or whether something really was missing, and then fix it for the resubmission.
- **Action:** I stopped assuming and checked what was actually committed to GitHub. I found real faults. The multivariate heading was buried inside another notebook cell, so a reader looking for that section could not find it. The Findings cell was nearly empty because it had been built before its content file was filled, and the README's list of five insights was blank. I also spotted that one finding called attendance a "strong" relationship while my own computed label said "weak" (r = 0.36), so I corrected the wording. I fixed the source file, rebuilt the notebook and wrote a script to verify that every required section existed with real text. I also added a plain-text copy of the report and a contents list at the top, so the key sections were impossible to miss.
- **Result:** My score went from 48 to 68 on the second attempt. The bigger lesson is that I now check my work the way a reviewer will see it, against the brief, before I submit.S