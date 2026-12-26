# Data and spreadsheets (25 prompts)

Never paste confidential or identifying data. Verify formulas and calculations in your own spreadsheet before relying on them.

## 01. Choose a spreadsheet layout
**Prompt:** Suggest a simple table layout for tracking [items/process]. Define each column and flag fields that may be sensitive or unnecessary.
**Example:** Track volunteer shifts with date, role, status, and contact preference.

## 02. Explain a formula
**Prompt:** Explain this spreadsheet formula piece by piece, including referenced cells and likely edge cases: [formula and intended result].
**Example:** Explain `=IF(B2="","",B2*C2)` to a beginner.

## 03. Write a formula from a rule
**Prompt:** Given this spreadsheet layout and rule, suggest a formula for [spreadsheet software if known]. Explain each reference and give a small test case: [layout and rule].
**Example:** Calculate line total from quantity in B2 and price in C2.

## 04. Find a formula error
**Prompt:** Review this formula, expected result, actual result, and sample rows. Identify likely causes and a safe test; do not claim to inspect the workbook: [details].
**Example:** A SUM formula misses rows added below row 50.

## 05. Clean inconsistent text
**Prompt:** Suggest spreadsheet steps to normalize these text inconsistencies while preserving original data. Include a backup/test approach and note ambiguous cases: [examples].
**Example:** City names vary in capitalization and have extra spaces.

## 06. Plan data validation
**Prompt:** Suggest data-validation rules for [column] based on this use. Include allowed values, blank handling, and cases a person must review: [requirements].
**Example:** A status column should allow “planned,” “active,” or “complete.”

## 07. Explain a pivot table
**Prompt:** Explain how to summarize [measure] by [categories] using a pivot table in [software if known]. State the required column structure and likely caveats.
**Example:** Total event registrations by month and event type.

## 08. Choose a chart
**Prompt:** Recommend a chart for comparing [data and question]. Explain what it makes easy to see and what it could obscure: [data description].
**Example:** Compare monthly attendance across three community programs.

## 09. Check a chart for clarity
**Prompt:** Review this chart description for misleading scales, missing labels, unclear units, or ambiguous time range. Ask what the data represents if absent: [description].
**Example:** Bar chart comparing weekly expenses with a truncated vertical axis.

## 10. Summarize a small dataset
**Prompt:** From these anonymized values, describe basic patterns and limitations. Show calculations only when transparent and do not infer causation: [data].
**Example:** Weekly counts of library program visits for eight weeks.

## 11. Spot missing data issues
**Prompt:** Review this data description for missing values, duplicates, inconsistent units, and collection bias. Suggest checks, not automatic deletion: [description].
**Example:** Survey responses include skipped questions and duplicate submissions.

## 12. Write a CSV import checklist
**Prompt:** Make a checklist for importing a CSV into [software], covering delimiter, encoding, headers, date formats, and safe handling of identifiers.
**Example:** Import a UTF-8 file with comma-separated columns and dates.

## 13. Compare averages
**Prompt:** Explain which summary statistics might be useful for these values and why. Consider skew and outliers; do not infer a population from a small sample: [values/context].
**Example:** Delivery times include many short trips and a few unusually long delays.

## 14. Draft a data dictionary
**Prompt:** Create a data-dictionary template for these columns with name, meaning, type, allowed values, source, and sensitivity note: [columns].
**Example:** Dataset has `date`, `program`, `count`, and `location`.

## 15. Plan duplicate detection
**Prompt:** Suggest a cautious way to identify possible duplicates in [dataset]. Explain matching fields, false positives, and how a person should confirm records before merging.
**Example:** A contact list has repeated names but inconsistent phone formatting.

## 16. Explain a percentage change
**Prompt:** Explain how to calculate percentage change from [old value] to [new value], state the formula, and note how to handle a zero starting value.
**Example:** Attendance changes from 40 to 52 participants.

## 17. Create a budget template
**Prompt:** Suggest a basic budget spreadsheet structure for [purpose] with planned and actual amounts. Include categories and a reconciliation check; do not offer financial advice.
**Example:** Plan expenses for a community book fair.

## 18. Review a data claim
**Prompt:** Review this claim against the supplied summary. Check denominator, time period, comparison group, and uncertainty; identify what raw data or methods are missing: [claim and summary].
**Example:** “Most members prefer evening meetings” based on a voluntary poll.

## 19. Plan a survey summary
**Prompt:** Outline a transparent summary of these survey results, including number of respondents, question wording, missing responses, and limits on generalization: [results].
**Example:** 32 optional responses to a neighborhood event survey.

## 20. Convert a rule to logic
**Prompt:** Restate this business rule as clear spreadsheet logic, identify ambiguous cases, and provide a small set of input/output examples before suggesting a formula: [rule].
**Example:** Mark an order “late” when shipped after its promised date.

## 21. Sort and filter safely
**Prompt:** Explain how to filter [records] by [condition] without accidentally excluding related rows. Include a quick check to confirm the filtered result: [layout].
**Example:** Show overdue tasks while keeping each row's owner and due date together.

## 22. Create a quality-check tab
**Prompt:** Propose simple checks for [dataset] such as blank required fields, invalid values, and duplicate IDs. Keep exceptions visible for human review: [columns/rules].
**Example:** Monthly inventory table must have a nonnegative quantity and unique item code.

## 23. Explain correlation cautiously
**Prompt:** Explain this correlation result in plain language. State that association alone does not show causation and list likely confounders to investigate: [result and context].
**Example:** Ice-cream sales and park attendance rise in the same months.

## 24. Make a spreadsheet handoff
**Prompt:** Draft a handoff note explaining this spreadsheet's purpose, data source, update cadence, formula assumptions, and known limitations: [details].
**Example:** Transfer a monthly room-booking tracker to a colleague.

## 25. Prepare a data privacy review
**Prompt:** Review these proposed spreadsheet columns for data minimization. Identify personal or sensitive fields, safer alternatives, and questions for the data owner: [columns and purpose].
**Example:** A club wants to track attendance and emergency contacts in one file.
