# Review

The agent runs the first part before it commits. I do the second part before I push or approve the next step.

## Agent

1. Compare the diff with the brief and the approved step. Remove what was not requested.
2. Run the tests for the change, then the full suite.
3. Check the diff against the conventions in `AGENTS.md` and the rules for that area.
4. Write the summary: what changed, what was tested, what was not, and any doubt.

## Me

1. Read the full diff, tests included. Would the test fail without the change?
2. Look for code that works but does not follow the project: old syntax, a repeated type, logic in the wrong layer.
3. Try the feature in the browser, including one wrong input.
4. If I correct the same thing twice, I add it to `AGENTS.md`. If a rule is no longer needed, I delete it.
