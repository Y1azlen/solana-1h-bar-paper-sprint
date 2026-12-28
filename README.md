# solana-1h-bar-paper-sprint

[![make.fun · u-bryanphan-solana-1h-bar-paper-4f6b32c7](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7) [![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Y1azlen/solana-1h-bar-paper-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7) [![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Y1azlen/solana-1h-bar-paper-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)

Paper-trading bot for make.fun's Solana 1H bars: EMA trend filter, momentum confirmation, ATR volatility sizing, hard stop and trailing exit. No real funds are traded.

## Run

The grader runs `python3 main.py`; the bot speaks the bars-replay protocol on stdin/stdout via the vendored SDK in `vendor/`.
