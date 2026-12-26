# Prompt basics: make a useful request

A useful prompt is a clear task with relevant context and a reviewable output. There is no magic wording that guarantees correctness.

## A simple structure

1. **Task:** What should the chat do?
2. **Context:** What does it need to know?
3. **Audience:** Who is the result for?
4. **Constraints:** What should it include, avoid, or fit?
5. **Output:** What format is easiest to review?
6. **Uncertainty:** What should happen if information is missing?

Copy-ready starter:

```text
Help me [task]. Context: [relevant details]. The audience is [audience].
Constraints: [length, tone, format, and exclusions]. Return [output shape].
If important information is missing, ask me before guessing. Label assumptions
and anything I should verify.
```

## Example

Vague: “Help with my presentation.”

More useful: “Help me outline a 5-minute presentation for first-year biology students explaining pollination. Use plain language, include one everyday analogy and three section headings, and avoid claims about local species. Mark any fact that needs checking.”

## Iterate with purpose

After reading the first result, give one or two concrete changes: “Keep the three headings, shorten each section to two bullets, and add a 30-second opening question.” Check the result rather than assuming the revision is accurate.

## Avoid oversharing

Give only the context needed for the task. Replace real names and confidential details with placeholders. See the [quality checklist](prompt-quality-checklist.md).
