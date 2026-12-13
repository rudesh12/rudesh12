# Hey, I'm Rudesh 👋

I build things to learn how they really work, and to make something useful out of as little as possible: free-tier servers, small budgets, one person's time.
Final-year Mathematics and Computing student at **NIT Hamirpur** (CGPA 9.07).

**LeetCode Knight** (1993) · 580+ problems across platforms on [Codolio](https://codolio.com/profile/rMVKlXq8) · **Amazon ML Summer School 2026**
---

## Things I've built

### ♠️ PokerPot: poker that keeps going when a server crashes
[Play it](https://pokerpot.duckdns.org) · [See it running live](https://giganticlamb2671.grafana.net/public-dashboards/7184e3b6d0954ab0bec7aa8b684b7b3c) · Go · Redis · MySQL · React

Real-time Texas Hold'em with friends or bots, for play chips. I built it to learn distributed systems properly, using only a free cloud tier. The goal I set myself: a server should be able to crash in the middle of a hand without anyone losing the hand or a single chip.

- Runs across several free-tier servers, with failover for the game servers and the cache.
- When I kill the server running a table mid-hand, another one picks it up and the same hand finishes, in about 14 seconds.
- Every chip is accounted for, and the live dashboard keeps checking that none have gone missing.

I learned a lot from the things that broke along the way, and I'm happy to talk through them.

### 📅 Cal Intern: internships, jobs and coding contests in one feed
[Try it](https://cal-intern-frontend.vercel.app) · [API docs](https://cal-intern.onrender.com/docs) · Python (FastAPI) · MongoDB · Gemini · Next.js

It started as a contest calendar I made for myself. Then I ran into the same problem with internships spread across dozens of sites, so it grew into this.

- Gathers listings from job boards and 50+ company career pages every hour, on free infrastructure.
- Reads your resume and ranks jobs by how well they fit you, leaving out unpaid and pay-to-apply posts.
- Has a chat assistant that searches jobs with you and points out the skills a role needs that you don't have yet.

### 💸 Razor402: giving AI agents a wallet, without handing them your card
[Code](https://github.com/rudesh12/Razor402) · Razorpay AI Buildathon 2026

The web has had a status code called **402 Payment Required** since 1997, reserved "for future use" and rarely used. I wondered whether AI agents that pay for things on their own could finally put it to work, so I built a prototype to find out.

- An agent can pay for an API only within limits a person has approved.
- Payments are built to never go through twice, and every step is kept in a record that shows if anyone changes it.

### 🌊 AidSync 3D: disaster response from drone photos
[Live demo](https://aid-sync.vercel.app/) · PyTorch · COLMAP · LightGlue

A team project to help rescuers see a disaster area before they get there. My part was two pieces:

- Turning ordinary aerial photos into a 3D model of the area.
- Predicting how a flood is likely to spread from the footage we have.

### Smaller ones
- **[PixelPro](https://photoeditor-frontend.vercel.app/)**: edit photos by just typing what you want.
- **[House Price Predictor](https://house-price-predictor-deploy.vercel.app/)**: a tuned LightGBM model behind a small web app. [Notebook](https://www.kaggle.com/code/rudeshkumar/houseprice-remaster)
- **[Calendar](https://calendar-frontend-five.vercel.app/)**: a simple calendar app with its own backend.

*PokerPot, Cal Intern and ML models and pipline for Aid Sync 3D have private source code; I'm happy to walk anyone through them.*

---

## Wins along the way

- 🏆 **Winner, CodeQuest Chronicles** ([certificate](https://drive.google.com/file/d/1Yvp2l06pEFVTjJLZgblbxrdDvFns_47d/view?usp=sharing))
- 🏆 **Winner, E-Cell Bulls Clash, NIT Hamirpur** ([certificate](https://drive.google.com/file/d/1yfSZz-rzShF6TVKPJAxCG8yoVB0HudKS/view?usp=sharing)
- **Dark Pattern Buster 2023:** Grand Finalist, led a team of 5 on spotting fake reviews ([certificate](https://drive.google.com/file/d/10KKMDoKk50dCTNCclFYCDXHXdkdmHbFL/view?usp=sharing))
- **Kaggle:** 4th of 30 teams in Global Hack Week Data; 366/929 in Image Matching Challenge 2024. Authored 65+ notebooks, around 50 public notebooks.
- **Flipkart Gridlock 2.0** and **Smart India Hackathon** participant

## Around campus

Web Lead at **CSEC NITH**, where I help run hackathons like HackSecure and HACK 5.0.
Coordinator at **MatCom NITH**, presented AidSync 3D in Nimbus event at college.

## What I reach for

Go · Python · C++ · TypeScript · SQL · FastAPI · React / Next.js · MySQL · Redis · MongoDB · Docker · GitHub Actions · PyTorch · training ML models and serving them behind APIs

## Say hi

[LinkedIn](https://www.linkedin.com/in/rudesh-kumar-40712b280/) · [LeetCode](https://leetcode.com/u/rudesh_kumar/) · [Codolio](https://codolio.com/profile/rMVKlXq8) · [Kaggle](https://www.kaggle.com/rudeshkumar) · [Portfolio](https://rudesh-portfolio.vercel.app/)
