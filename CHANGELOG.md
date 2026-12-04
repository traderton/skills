# Changelog

All notable changes to this skills collection are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Every skill declares what it needs from its host in `metadata.requires`. The words are defined in the openaidom-skills README. The prose in each skill is unchanged.
  - ai4trade-trading-signals: `web-research, filesystem, durable-storage, trading, messaging`
  - crypto-trading: `trading, messaging`
  - crypto-bot-management: `trading, messaging`
  - crypto-risk-monitoring: `trading, messaging, task-continuity`
  - crypto-ict-swing-trading: `trading`
- Skills: ai4trade-trading-signals, crypto-trading, crypto-bot-management and crypto-risk-monitoring
- Skills: crypto-ict-swing-trading, merging the former herobids ICT swing playbooks (bullish and bearish) into one direction-symmetric skill
- Initial commit

### Changed
- Every skill has a `#` heading, so an agent can read it by section (four had none), and the two long skills (crypto-trading, crypto-ict-swing-trading) start with a short procedure whose steps name the section they need. No rule is reworded: the text is only reordered and headed. The one changed phrase is in crypto-ict-swing-trading, where "as described above" now reads "as described under Exits" because the procedure moved above the sections.
  - crypto-trading: a `## Procedure` first; the setup, observe, assess, decide, strategy preset and user-talk blocks keep their order under `##` headings; the long list of terms moves to the end under `## Terms`.
  - crypto-ict-swing-trading: the former "Summary of the flow" is now the `## Procedure` at the top, with a `Needs:` section per step; the rest is under headings.
  - crypto-bot-management, crypto-risk-monitoring: a title heading.
  - ai4trade-trading-signals: `## Each run` comes before `## Capabilities you may need`.
- crypto-trading, crypto-risk-monitoring: `get_account_summary` wording now matches what the tool returns. `initialCapital` is the configured allocation, not current funds; size from `equity` or `availableCapital`; figures exclude funding and bot books. `get_analytics` is described as realized-only (no unrealized P&L).

- crypto-trading: added novice communication guidance (plain language with terms explained, money-based risk, at most two questions per message, recommended defaults, numbered choices) and the ordered setup questions.
- crypto-trading: added definitions of the execution and authorization modes, the terms the tools assume (venue types, instrument, perpetual, funding rate, size, slippage, P&L, drawdown, daily loss limit, regime), and a note on tools with similar names (`get_funding_rates` / `get_funding_info`, `search_tokens` / `discover_tokens`).
- crypto-trading: ask-once setup flow, research-only until the user answers, and funding guidance using `get_funding_info`.
- crypto-trading: no ask-once question and no setup tool. The trading connection comes from `request_connection`; Traderton starts the profile in a test mode with a default capital; the agent states what is in effect using `get_account_summary`; and going live is started by the user, never the agent.
