# ifs-community-scanner

First agent: a Claude Code subagent that scans community.ifs.com and writes a ranked report of the top 50 unanswered, high-engagement, unresolved questions.

## Run it (no install, free tier of tooling)
1. Create a private GitHub repo, push this folder to it (GitHub web upload works).
2. Open Claude Code on the web, connect that repo, start a session.
3. Prompt: `Use the ifs-community-scanner agent to produce today's report.`
4. Review `reports/ifs-unanswered-<date>.md`. Commit it.

## Check before trusting it
- Open 5 random rows from the report; confirm participants/replies match the live topic.
- Confirm the header's explanation of the three listing numbers is correct.

## Later
- Schedule it weekly once two manual runs look right.
- Add a second agent (e.g. one that drafts answers from the ifs-financials skills) only after this one is trusted.
