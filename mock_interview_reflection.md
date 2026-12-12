# Mock Interview Reflection

| | |
|---|---|
| **Candidate** | Eunice Livingproof |
| **Interviewer** | Hannah Miriu |
| **Date** | 12 December 2026 |
| **Format** | Recorded online call, about 7 minutes |
| **Role practised** | Data Analyst |

## Questions covered

1. What is a LEFT JOIN?
2. How do you handle missing data?
3. What is the difference between the median and the mean?
4. What does a p-value mean?
5. How would you investigate a sudden drop in sales, in five steps?

## What went well

- **I linked my answers to my capstone.** I explained how a LEFT JOIN from users to their first funded deals kept never-activated users in the denominator. I also explained how I flagged missing county values and why I reported the median deal instead of the mean.
- **I explained my reasoning, not only definitions.** For missing data, I started by asking why the data is missing, then covered dropping, imputing, flagging and documenting.
- **I handled the scenario question in a logical order.** I checked that the drop was real, found when it started, broke it down by segment, looked for events, quantified the impact and recommended action.
- **I was confident.** I said at the start that I was ready, and Hannah described my sales-drop answer as clear and step by step.

## What I will improve

| Area | What happened | Stronger answer |
|---|---|---|
| INNER JOIN wording | I said it can drop "columns or the rows". | An INNER JOIN drops **rows** that have no match. It does not drop columns. |
| LEFT JOIN definition | My explanation of unmatched rows was hard to follow. | "It returns every row from the left table and the matching rows from the right. Where there is no match, the right-hand columns are NULL." |
| Mean and median | I did not define the mean, and I repeated the point about extreme values. | "The mean is the total divided by the count. The median is the middle value after sorting. I use the median for skewed data because outliers affect it far less." |
| P-value | I did not mention a significance threshold, what a p-value cannot tell us, or a project example. | "It is the probability of a result at least this extreme if there were no real effect. It is not the probability that the result is due to chance. A small value, often below 0.05, is evidence against no effect, but it does not show that the effect is large or important." |
| Sales drop | I was asked for five steps but gave about six, and my numbering slipped. | 1. Confirm the data is complete and the drop is real. 2. Find when it started and compare with similar periods. 3. Break it down by branch, product, channel and customer segment. 4. Check for stockouts, price changes and campaigns ending. 5. Report the impact, likely cause, confidence level and recommendation. |
| Capstone evidence | I described my findings without figures. | Add one number to each example, such as the share of users activated, the count of missing counties, or the mean and median deal values. |
| Behavioural questions | None were asked, so I did not practise the STAR method aloud. | Prepare two STAR stories and ask my next interviewer to include them. |

## Practice plan

| When | Action | Target |
|---|---|---|
| Days 1–2 | Rewrite my five technical answers and look up the capstone figures. | Each answer has a one-sentence definition, one example and one number. |
| Days 3–5 | Record myself answering all five questions once a day, then replay the recording. | Each answer takes 45–75 seconds, with no repeated points or wording errors. |
| Days 6–7 | Write and rehearse two STAR stories: one about a data-quality problem and one about meeting a deadline. | Each takes under 2 minutes and ends with a clear result. |
| Week 2 | Do a full 20-minute mock interview with technical, behavioural and follow-up questions. | Answer all questions without notes and ask the interviewer for two specific points of feedback. |
