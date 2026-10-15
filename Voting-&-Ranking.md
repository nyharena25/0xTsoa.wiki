# 🗳️ Voting & Ranking

- Every setup in `configs/` gets one dedicated vote issue, created automatically by `scripts/ensure-vote-issues.ts`.
- 👍 ❤️ 🎉 reactions on that issue count as community approval.
- At build time, `scripts/fetch-votes.ts` reads the reactions and writes `src/generated/votes.json`. Public repos need no token for this.
- A nightly scheduled build keeps the rankings up to date.

**🗳️ To vote, open a setup’s vote issue on GitHub and react. That’s all.**