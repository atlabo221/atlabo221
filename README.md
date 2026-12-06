## Hi, I'm atlabo

Independent builder. I build with AI coding agents: Claude Code writes the code, OpenAI Codex independently reviews the important changes, and automated tests must pass before a change is merged.

### Projects (private)

**Horse-race prediction and automated betting (machine learning)**
- Prediction models for Japanese horse races (JRA), built from official race data.
- **Weekly upgrades:** every week a new version of the prediction model is trained and tested on 15-20 years of past races. The live model is upgraded only when the new version is clearly better.
- **Fully automated on race days:** it predicts each race minutes before the start, places bets automatically, and updates a live mobile dashboard with predictions, bets and results as each race finishes.

**WorkForge (toolkit for AI coding agents)**
- Cuts the tokens and back-and-forth that coding agents spend:
  - runs long jobs in the background and wakes the agent once when they finish
  - checks instructions for missing or unclear points before they are sent to an agent
  - checks an agent's "done" report against the actual files before accepting it
  - turns large logs and data files into short summaries

The code is private because the race data is licensed for personal use only.
