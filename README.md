# PlaytimeSport 🏸

**Live at [www.playtimesport.in](https://www.playtimesport.in)**

Welcome to the public documentation and issue tracker for **PlaytimeSport**, an end-to-end badminton tournament management platform. 

> **Note:** The core engine of PlaytimeSport is currently closed-source. This repository serves as the central hub for our public roadmap, release notes, bug reporting, and feature requests.

---

## 🚀 Current State: v0.5 

PlaytimeSport is currently live and capable of running end-to-end tournaments. Here is what is supported in the current version:

**Tournament & Bracket Management**
- **Multiple Formats:** Support for Round Robin (circle method), Single-Elimination Knockout, and Pool → Knockout formats.
- **Smart Bracket Logic:** Auto-generates fixtures, separates top seeds in knockouts, and evenly distributes byes.
- **Bulk Onboarding:** Seamless player seeding and enrollment via CSV upload.

**Live Scoring & Referee Tooling**
- **BWF-Standard Rules:** Built-in logic for best of 3, 21 points, and deuce to 30.
- **Mobile-Optimized Referee Portal:** PIN-based, scoped login for referees to score matches point-by-point directly from their phones.
- **Auto-Progression:** System automatically ends games and advances winners through the bracket based on live score inputs.

**Public Experience**
- **Live Leaderboards:** Admin-toggleable public links for players and fans to track standings.
- **Real-Time Standings:** Tiebreaker chains (wins → head-to-head → game diff → point diff) calculate automatically. Auto-refreshes every 30 seconds.

---

## 🚧 Known Limitations (Where it lacks)

We are iterating quickly, but for full transparency, v0.5 does not yet support:
- **Global Player Profiles:** Currently, player data is isolated per tournament. There is no global history or cross-tournament tracking.
- **Doubles Management:** Native logic for grouping and managing doubles partners is still under development.
- **True Real-Time WebSockets:** The public leaderboard currently relies on aggressive polling (30s intervals) rather than live WebSockets.

---

## 🗺️ The Roadmap (What's Coming)

Here is what is on the docket for future releases:
- Player profiles and historical cross-tournament data
- Doubles partner management
- Tournament bracket PDF/print export
- Multi-admin support and tournament invites
- Live score updates via WebSocket
- Player check-in and draw ceremony flows
- A global ranking system

---

## 🐛 Feedback & Issue Tracking

Since the codebase is private, we rely on this repository to hear from you. 

- **Found a bug?** Open an issue using our Bug Report template.
- **Have a feature request?** Open an issue to start a discussion. 

Please check existing issues before opening a new one to avoid duplicates.
