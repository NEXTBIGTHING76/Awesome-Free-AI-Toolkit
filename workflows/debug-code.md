# Workflow: debug code safely

1. Remove secrets and private data; share the smallest relevant code snippet.
2. State the expected behavior, actual behavior, exact error, and environment/version if known.
3. Ask for likely causes ranked by evidence, not a full rewrite.
4. Request one minimal change and a focused test case.
5. Review the diff yourself; check dependencies and security implications.
6. Run tests locally in a safe environment and report actual results. The chat cannot claim tests passed unless you ran them.

Never run an unfamiliar destructive command just because a chat suggested it.
