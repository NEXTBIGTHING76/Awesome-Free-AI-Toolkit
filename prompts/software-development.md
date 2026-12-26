# Software development (25 prompts)

Share only code you are permitted to disclose. Remove credentials and private data; run and test suggestions yourself.

## 01. Explain unfamiliar code
**Prompt:** Explain this code for a [experience level] developer. Summarize its purpose, inputs, outputs, and flow; label anything you cannot infer: [code].
**Example:** A beginner shares a small JavaScript function that filters a list.

## 02. Understand an error
**Prompt:** Given the exact error, expected behavior, actual behavior, and snippet below, list likely causes ranked by evidence. Ask for missing context instead of guessing: [details].
**Example:** Python reports `KeyError: 'email'` while processing a dictionary.

## 03. Propose a minimal bug fix
**Prompt:** Find the smallest likely fix for this bug. Explain the root cause, show a focused patch, and propose a regression test. Do not claim to run code: [snippet and reproduction].
**Example:** A loop skips the final item in a list.

## 04. Review a function
**Prompt:** Review this function for correctness, edge cases, readability, and security concerns relevant to its behavior. Prioritize actionable findings and explain uncertainty: [function and context].
**Example:** Review a function that validates a user-entered date.

## 05. Write unit-test cases
**Prompt:** Suggest unit tests for [function] covering normal, boundary, and invalid inputs. Use [test framework] syntax only if enough context is provided; otherwise describe cases: [function].
**Example:** Test a formatter that receives empty, one-item, and multi-item lists.

## 06. Explain an algorithm
**Prompt:** Explain [algorithm] with intuition, a small worked example, time/space complexity if supported, and one limitation.
**Example:** Explain binary search to a beginner using a sorted list of 16 names.

## 07. Compare two approaches
**Prompt:** Compare [approach A] and [approach B] for [constraints]. Discuss maintainability, complexity, and likely edge cases; state assumptions and avoid unsupported benchmarks.
**Example:** Compare a dictionary lookup with scanning a short list in Python.

## 08. Refactor for readability
**Prompt:** Suggest a behavior-preserving readability refactor for this code. Show a small diff and list assumptions that should be tested: [code].
**Example:** Refactor a long conditional that assigns shipping categories.

## 09. Add input validation
**Prompt:** Identify appropriate validation for [input] in this context. Distinguish validation from sanitization, show a minimal example in [language], and name cases to test.
**Example:** Validate a user-supplied page number as a positive integer.

## 10. Review an API design
**Prompt:** Review this API endpoint sketch for clear naming, predictable errors, and input/output consistency. Ask about unspecified requirements: [sketch].
**Example:** A small library endpoint to create and list reading notes.

## 11. Explain a regular expression
**Prompt:** Explain this regular expression piece by piece, give three strings it matches and three it does not, and flag limits in the intended use: [regex and purpose].
**Example:** A pattern intended to find simple `name@example.com` strings.

## 12. Plan a database schema
**Prompt:** Propose a simple schema for [use case] and explain entities, relationships, and tradeoffs. Mark assumptions; do not overdesign beyond the stated requirements: [requirements].
**Example:** Track books, borrowers, and loan dates for a small club.

## 13. Review a SQL query
**Prompt:** Explain this SQL query and identify potential correctness or performance concerns based only on the schema and query supplied. Suggest test data for edge cases: [schema and query].
**Example:** A grouped sales query that omits items with zero orders.

## 14. Explain a Git change
**Prompt:** Explain this diff in plain language. Summarize behavior changes, risks, and questions a reviewer should ask. Do not infer files not shown: [diff].
**Example:** A diff that adds retry handling around one network request.

## 15. Write a useful commit message
**Prompt:** Suggest three concise commit messages for this change, each describing the user-visible or technical intent without claiming unverified outcomes: [change summary].
**Example:** Add validation for empty signup email fields.

## 16. Document a function
**Prompt:** Draft concise documentation for this function based on its code and supplied contract. Include parameters, return value, errors, and an example only when justified: [code].
**Example:** Document a helper that converts minutes into hours and minutes.

## 17. Find missing edge cases
**Prompt:** For [feature], list likely edge cases grouped by input, state, and environment. Prioritize those that could change correctness: [feature description].
**Example:** A shopping-cart total that handles discounts and zero items.

## 18. Create a debugging checklist
**Prompt:** Create a short, ordered debugging checklist for [symptom] in [stack]. Start with low-risk observations and avoid destructive steps: [context].
**Example:** A web page sometimes renders stale profile data.

## 19. Explain asynchronous code
**Prompt:** Trace the order of events in this asynchronous code. Explain what is awaited, what can fail, and where race conditions might occur: [code].
**Example:** A UI loads two resources and updates a shared status flag.

## 20. Review error handling
**Prompt:** Review how this code handles errors. Identify swallowed failures, unclear messages, and recovery assumptions; suggest precise, observable behavior: [code and desired behavior].
**Example:** A file import silently skips malformed rows.

## 21. Make a code example beginner-friendly
**Prompt:** Rewrite this example for a beginner while preserving the concept. Add brief explanations, avoid unnecessary dependencies, and identify what must be installed or configured: [example].
**Example:** A command-line “hello world” in Rust with unexplained flags.

## 22. Inspect a dependency choice
**Prompt:** Create a decision checklist for whether [dependency] is appropriate for [project]. Include maintenance, license, security, and simpler alternatives; do not claim current package facts without sources.
**Example:** Decide whether a small static site needs a date-formatting package.

## 23. Think through security boundaries
**Prompt:** Threat-model this feature at a beginner-friendly level. Identify assets, trust boundaries, plausible abuse cases, and mitigations to investigate; do not claim this is a complete audit: [feature].
**Example:** A form that accepts a filename and returns a downloaded report.

## 24. Make a migration plan
**Prompt:** Outline a cautious migration from [current state] to [target state]. Include compatibility checks, backups or rollback considerations, and validation steps; do not issue destructive commands: [context].
**Example:** Move a small project from one supported runtime version to another.

## 25. Explain a test failure
**Prompt:** Compare the failing test, expected result, actual result, and implementation. Suggest the most informative next check; do not modify the test merely to make it pass: [details].
**Example:** A date test fails only at the end of a month.
