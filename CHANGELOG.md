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
- crypto-trading, crypto-risk-monitoring: `get_account_summary` wording now matches what the tool returns. `initialCapital` is the configured allocation, not current funds; size from `equity` or `availableCapital`; figures exclude funding and bot books. `get_analytics` is described as realized-only (no unrealized P&L).

- crypto-trading: added novice communication guidance (plain language with terms explained, money-based risk, at most two questions per message, recommended defaults, numbered choices) and the ordered setup questions.
- crypto-trading: added definitions of the execution and authorization modes, the terms the tools assume (venue types, instrument, perpetual, funding rate, size, slippage, P&L, drawdown, daily loss limit, regime), and a note on tools with similar names (`get_funding_rates` / `get_funding_info`, `search_tokens` / `discover_tokens`).
- crypto-trading: ask-once setup flow, research-only until the user answers, and funding guidance using `get_funding_info`.
- crypto-trading: no ask-once question and no setup tool. The trading connection comes from `request_connection`; Traderton starts the profile in a test mode with a default capital; the agent states what is in effect using `get_account_summary`; and going live is started by the user, never the agent.
