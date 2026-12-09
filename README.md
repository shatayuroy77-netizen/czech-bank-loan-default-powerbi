# Loan Default Risk Analysis: Czech Bank (1993–1998)

**Power BI · Power Query (M) · DAX**

A 4-page Power BI report built from stakeholder briefs, using the real, anonymised Berka dataset from a Czech bank (PKDD'99). Each page answers one stakeholder's questions and ends with insights, a suggested action and a data note.

![Overview](images/1_overview.png)

## Key findings

- **682 loans, 103.3M Kč lent.** 11.1% of loans went bad, but 15.1% of the money did, because bad loans were bigger.
- **Loan size drives risk, region does not.** Large loans (250K Kč and over) defaulted at 23.0% vs 7.5% for small ones (3.1×). No region crossed the red-flag line (1.5× the bank average).
- **Card holders repay far better.** 2.9% default vs 13.9% without a card (4.7×). Age, gender and statement frequency stayed close to the 11.1% average.
- **Penalty interest before the loan is the clearest warning sign.** 89.7% of those loans defaulted vs 7.7% of the rest (11.7×), though only 29 accounts had one.
- **Watchlist: 3 accounts.** Of the running loans that are still paying, only 3 had a penalty, a list the operations team can call in a day.

## The brief

| Page | Stakeholder | Their decision |
|---|---|---|
| Overview | Head of Lending | How healthy is the loan book? |
| Risk Drivers | Chief Risk Officer | Which loans need tighter approval checks? |
| Customer Profile | Product & Marketing Manager | Which customers to target with loan offers |
| Early Warning | Head of Operations | Which accounts to put on a call watchlist, and what sign should trigger it |

## Dashboard pages

**Risk Drivers**: for the Chief Risk Officer

![Risk Drivers](images/2_risk_drivers.png)

**Customer Profile**: for the Product & Marketing Manager

![Customer Profile](images/3_customer_profile.png)

**Early Warning**: for the Head of Operations

![Early Warning](images/4_early_warning.png)

## Checks that changed the story

- **Young loans.** 1998 showed only 2.5% default, but most of those loans were still new and had not had time to go bad. I treated 1998 as incomplete rather than as an improvement.
- **Penalty timing.** Counting every penalty showed a 135× risk, but most penalties came *after* the loan went bad, so they were a result, not a warning. I compared each penalty date with the loan date and kept only penalties before the loan.
- **Account growth.** Money moving in and out rose steadily, but the number of accounts grew about 4× (1993–1997). The growth came from more customers, not bigger spending. A 100% stacked chart confirmed the transaction mix stayed stable from 1994.
- **Median, not average.** A few rich accounts pulled the average balance about 16% higher, so the typical balance uses the median (33,143 Kč).
- **Totals add up.** Every segmented chart was checked to add back to 682 loans and 76 bad loans.

## Data model

![Data model](images/5_data_model.png)

The model is built around **account**. Three fact tables (loan, order, transaction) link to it many-to-one; district and client describe it, and disposition links accounts to their cards. A DAX Calendar table filters both loans and transactions by date.

- Many-to-one, single-direction relationships throughout
- Fixed a many-to-many client–account link by adding the account owner to the account table
- client → district is kept inactive: district already filters through account, and a second active path would make filters ambiguous

## How it was built

**Power Query**
- Cleaned 8 related tables (1M+ transactions); rebuilt YYMMDD dates and decoded the Czech birth number into gender and age
- Merged card type into the account table, because filters only flow from the one side to the many side
- Built penalty flags with Reference queries (filter, Group By) and a date comparison against the loan date

**DAX**
- Measures built on measures (`Default Rate = DIVIDE([Bad Loans], [Total Loans])`)
- `CALCULATE` with filters for segment rates and risk ratios (3.1×, 4.7×, 11.7×)
- Constant measures for reference lines (bank average, 1.5× red flag)
- A calculated `Month Start` column for a continuous monthly trend

**Report design**
- Each page header states the question it answers, and chart titles state the finding, not just the topic
- Lines only where categories have a natural order (years, loan size, age); separate groups like region, card type or gender use dots, so no false trend is implied
- Edit interactions so the year slicer does not cut the trend charts or the watchlist, which need the full picture
- Data bars on the watchlist, so the riskiest account stands out first

## What the data can't answer

- Income, job, marital status, complaints and counter wait times are not in the dataset
- Small groups (Gold cards: 16 loans, Junior: 21, pre-loan penalty: 29 accounts) are flagged as signals, not proof
- The brief asked for a separate card view for marketing. I built it, but it did not support a decision: we only know card holders repay well from those who borrowed. I left it out rather than show charts without a story

## Files

- `Loan Default Risk Analysis_Czech Bank (1993–1998).pbix`: the Power BI report (open in Power BI Desktop, free)
- `Czech_Bank_Loan_Review.pdf`: all four pages as a PDF, for viewing without Power BI
- `Stakeholder_Briefs_Czech_Bank.pdf`: the four briefs the pages answer
- `images/`: page and data model screenshots

**Data:** Berka Dataset, PKDD'99 Discovery Challenge

**Author:** Shatayu Roy · [LinkedIn](https://www.linkedin.com/in/shatayu-roy) · [GitHub](https://github.com/shatayuroy77-netizen)
