# Bank Marketing Campaign Analysis

A Python (pandas) analysis of 41,188 phone-campaign calls made by a Portuguese bank to sell term deposits. Ten business questions, with recommendations for the campaign team.

## Result in brief

Calls beyond the fifth were 14.6% of all calls and produced 4.0% of subscriptions. Customers aged 25 and over who had subscribed in an earlier campaign and were reached by cellular were 2.9% of the call list but 16.6% of subscriptions. The largest difference in the data was the campaign year: the yes rate was 4.8% in 2008, 19.5% in 2009 and 52.1% in 2010, and several patterns that looked clear across all years changed when each year was examined on its own.

## What I built

- A reproducible analysis of 41,188 contact records: raw data loaded unchanged, 12 exact duplicates removed (41,176 kept), 10 cleaning decisions documented in [`docs/decision-log.md`](docs/decision-log.md), and the clean data validated against the raw data.
- Ten business questions, one notebook each, with the findings written in plain language and every figure traceable to a table in [`docs/findings.md`](docs/findings.md).
- Recommendations for the campaign team, with who would act and the evidence for each, below.

## What I found

| # | Business question | Main answer |
|---|---|---|
| 1 | How many customers subscribed, and how many calls did it take? | 4,639 of 41,176 customers (11.3%) subscribed. Calls per subscription fell from 57.9 in 2008 to 10.9 in 2009 and 3.7 in 2010. |
| 2 | Which age groups have the highest yes rate? | The oldest and youngest customers responded best overall, but the pattern appears clearly only in 2009. |
| 3 | Which jobs and education levels have the highest yes rate? | Differences appear mainly in 2009. Students and retired customers responded best, and blue-collar and services customers worst. |
| 4 | Is a customer's financial profile linked to saying yes? | Housing and personal loans make little difference. A missing credit default record goes with a lower yes rate, mostly because those customers were contacted in 2008. |
| 5 | Do contact method, month and weekday change the yes rate? | Cellular beat telephone in every year, by 1.4 to 2.0 times, not the 2.8 times shown overall. Monthly differences are mostly differences between years. The weekday matters little. |
| 6 | Where does extra calling stop paying off? | Calls beyond the fifth were 14.6% of calls and 4.0% of subscriptions. A limit of five calls per customer would have saved 14.6% of calls at the cost of 4.0% of subscriptions. |
| 7 | Do customers from an earlier campaign respond differently? | An earlier success subscribed at 3.0 times the rate of never-contacted customers in 2009 and 1.7 times in 2010. An earlier failure subscribed less than a first contact in every year. |
| 8 | How do call lengths differ between customers who subscribed and those who did not? | The median last call lasted 449 seconds for subscribers and 164 seconds for the others. This describes what happened and is not a way to choose customers. |
| 9 | Does the economic climate change the yes rate? | The economic indicators identify the year, so their effect cannot be separated from everything else that changed. No causal claim is made. |
| 10 | Which combinations of customer and campaign features do best and worst? | Customers with an earlier success, contacted by cellular, are the strongest segments (2.9% of customers, 16.6% of subscriptions). Earlier failures by cellular and never-contacted customers by telephone, aged 25 to 54, are the weakest (39.9% of customers, 21.5% of subscriptions). |

## What should change

These are recommendations to test, not proven effects. The data shows associations, and the bank chose whom to call, when and by which channel. The figures describe what happened in this campaign. They are not forecasts, and the data contains no call costs or deposit values. The table numbers in brackets refer to [`docs/findings.md`](docs/findings.md).

| # | What should change | Who would act | Evidence from this campaign |
|---|---|---|---|
| 1 | Pilot a limit of five calls per customer, and test a limit of three | Campaign manager | A limit of five would have saved 15,425 calls (14.6%) and given up 186 subscriptions (4.0%): 82.9 calls saved per subscription given up, against 22.8 for the campaign as a whole. A limit of three would have saved 28,043 calls (26.5%) and given up 555 subscriptions (12.0%). The saving at a limit of five was largest in 2008 (17.9% of calls for 9.0% of subscriptions) and smallest in 2010 (3.1% of calls for 2.0%). The right limit depends on call costs and deposit values, which the data does not contain. (Table 6.4) |
| 2 | Start call lists with customers aged 25 and over who subscribed in an earlier campaign and are reached by cellular | Campaign manager | These three segments are 1,183 customers (2.9% of the list) and 768 subscriptions (16.6%). They were above their year's yes rate in both years where they can be measured: 2.67 to 3.41 times in 2009 and 1.39 to 1.57 times in 2010. Customers with an earlier success subscribed at 3.0 times the rate of never-contacted customers in 2009 and 1.7 times in 2010. (Tables 10.2, 10.3, 7.2) |
| 3 | Call last: customers with an earlier failure reached by cellular at ages 25 to 54, and customers never contacted before who are reached by telephone at ages 25 to 54 | Campaign manager | Together 16,445 customers (39.9% of the list) and 999 subscriptions (21.5%), below their year's yes rate in every year where they can be measured. Customers with an earlier failure subscribed less than never-contacted customers in every year: 3.4% against 4.9% in 2008, 12.9% against 18.7% in 2009 and 34.6% against 44.8% in 2010. "Last" does not mean "never". (Tables 10.2, 10.3, 7.2) |
| 4 | Use cellular rather than telephone where possible | Call centre manager | Cellular beat telephone in every year: 5.7% against 3.9% in 2008, 19.9% against 14.7% in 2009 and 57.7% against 28.4% in 2010, 1.4 to 2.0 times. Telephone was 36.5% of the call list and 17.0% of subscriptions. The data does not show that the channel itself caused the difference. (Tables 5.1, 5.2) |
| 5 | For customers with an earlier success, test a follow-up 3 to 6 days after the earlier contact | Campaign manager | Yes rate of 64.8% at 3 to 4 days and 69.4% at 5 to 6 days, against 53.9% at 0 to 2 days and 56.9% at 8 to 14 days. Recorded for 1,515 customers only, and not tested within each year. (Table 7.5) |
| 6 | Record a customer ID, the date of every contact and the credit default status for every customer | Data owner and IT team | There is no customer ID, so repeated customers cannot be identified. There is no date, so the campaign year had to be inferred from the row order. The credit default status is unknown for 8,596 customers (20.9% of the list). (Table 4.1, decision 10) |
| 7 | Compare each campaign with its own period, not with a pooled average | Analytics lead and management | The yes rate was 4.8% in 2008, 19.5% in 2009 and 52.1% in 2010, and calls per subscription were 57.9, 10.9 and 3.7. (Tables Y.1, 1.3) |

**How to test any of these.** Apply the new rule to a randomly chosen half of the call list, keep the other half as before, and compare the yes rate and the number of calls per subscription between the two halves over the same weeks. Compare within the same period, because the yes rate differed enormously between years.

**What does not lead to an action**

- **Age, job and education (questions 2 and 3).** The differences appear mainly in 2009 and do not hold in the other years, so they are not a basis for prioritising calls without a test.
- **Housing and personal loans (question 4).** They make little difference to the yes rate.
- **Call length (question 8).** It is only known once the call ends, so it describes what happened and cannot be used to choose customers.
- **Economic indicators (question 9).** They identify the year, so their effect cannot be separated from everything else that changed.

## How the results were checked

- The raw data is never changed. Every cleaning step is reconciled against the raw data, and the saved clean file is validated from a separate notebook.
- The data has no year column. The campaign year is inferred from the row order and confirmed by a second, independent method (decision 10).
- Every main result is checked within each year. For example, customers with an earlier failed contact looked better than first-time contacts overall (14.2% against 8.8%) and were worse in every year.
- Groups too small to report are marked n/a, and each section of the report states what the data cannot show.

## What the data cannot show

- **Causes.** All findings are associations. The bank chose whom to call, when and by which channel.
- **The reason for the differences between years.** The economy, whom the bank called and how the campaign was run all changed together.
- **Individual customers.** There is no customer ID, so one person may appear more than once.
- **Costs and values.** There are no call costs or deposit amounts, so no break-even point can be calculated.

## Repository structure

    bank-marketing-analysis/
    ├── data/
    │   └── README.md                         source, citation, how to download
    ├── docs/
    │   ├── decision-log.md                   every data decision, with its reasoning and limits
    │   └── findings.md                       the ten business questions, in plain language
    ├── notebooks/
    │   ├── 01_load_raw.ipynb                 load the raw data unchanged
    │   ├── 02_profile_raw.ipynb              profile the raw data
    │   ├── 03_build_clean.ipynb              apply the decisions, save the clean data
    │   ├── 04_profile_clean.ipynb            validate the clean data against the raw data
    │   └── analysis/
    │       ├── q01_overall_result_and_calling_effort.ipynb
    │       ├── q02_age_and_life_stage.ipynb
    │       ├── q03_job_and_education.ipynb
    │       ├── q04_financial_profile.ipynb
    │       ├── q05_contact_channel_and_calendar.ipynb
    │       ├── q06_repeated_contacts.ipynb
    │       ├── q07_previous_campaign.ipynb
    │       ├── q08_call_duration.ipynb
    │       ├── q09_economic_context.ipynb
    │       └── q10_best_and_worst_segments.ipynb
    ├── .gitignore
    ├── README.md
    └── requirements.txt

## How to reproduce

1. Download `bank-additional.zip` from the UCI page below, and place `bank-additional-full.csv` in the `data/` folder.
2. Install the packages: `pip install -r requirements.txt`
3. Run the notebooks in `notebooks/` in numbered order. `03_build_clean.ipynb` saves `data/bank_marketing_clean.parquet`, which the analysis notebooks read.
4. Run the notebooks in `notebooks/analysis/` in any order.

## Data and citation

- **Source:** Bank Marketing dataset, UCI Machine Learning Repository (https://archive.ics.uci.edu/dataset/222/bank%2Bmarket), CC BY 4.0. The data files are not committed. See `data/README.md`.
- Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306

## Author

Friday Onojah. GitHub: [HonourJAH](https://github.com/HonourJAH). LinkedIn: [linkedin.com/in/friday-onojah-9a5698219](https://www.linkedin.com/in/friday-onojah-9a5698219).
