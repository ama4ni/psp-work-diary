[Sprint_Risk_Worksheet (1).md](https://github.com/user-attachments/files/25393034/Sprint_Risk_Worksheet.1.md)
# Sprint Risk Identification Worksheet

Use this worksheet during sprint planning to identify, prioritise, and mitigate risks
for your upcoming one-week sprint.

---

## Team Details

- **Team Name:**  Bochum group 2 
- **Sprint Dates:**  Mon 16th Feb 2026- Fri 20th Feb 2026
- **Project / Client:**  Bochum

---

## Step 1: Identify Risks

List risks that could impact your sprint. Consider:
- Technical risks
- Data & API risks
- People & availability
- Process & planning
- External / client dependencies

|                                                          Risk Description                                                          |      Category       | Likelihood (L/M/H)  | Impact (L/M/H)  | Priority  |
|:----------------------------------------------------------------------------------------------------------------------------------:|:-------------------:|:-------------------:|:---------------:|:---------:|
| API access delays / unclear auth or rate limits for Travel South Yorkshire (real time departures) and/or Weather (keys not ready)  | Data & API          | H                   | H               | P1        |
|   Google Maps setup issues (API key, billing, Android manifest/iOS plist config) blocking Map & POIs work                          | Technical           | M                   | H               | P1        |
|   Team is new to Flutter → slower delivery, bugs, unclear architecture patterns (Bloc/Riverpod/state management)                   | People/Technical    | H                   | M               | P1        |
|   Merge conflicts / inconsistent code style because multiple people working in same screens/models without clear structure         | Process/Planning    | M                   | H               | P1        |
|   Accessibility MUSTs not met (text scaling, semantics, contrast, simple language) by demo day                                     | Quality/Client      | M                   | H               | P1        |
|   iOS build/testing issues (Xcode signing, simulator differences) reducing “available on iOS & Android” confidence                 | Technical/External  | M                   | M               | P2        |
|   Over scoping: trying to complete too many MUST items in 1 week:demo feels unfinished                                           | Process/Planning    | H                   | M               | P2        |
|   Data quality for POIs/stops (missing coords, wrong categories) makes map/search/nearest feel broken                              | Data                | M                   | M               | P3        |

|                                                                                    Risk Description                                                                                    |          Category          | Likelihood (L/M/H) | Impact (L/M/H) | Priority |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------: | :----------------: | :------------: | :------: |
| Offline datasets (POIs/stops/car parks/EV/council services) are missing, inconsistent, or inaccurate (bad coordinates, duplicates, wrong categories) → “nearest” and lists feel broken |            Data            |         H          |       H        |    P1    |
|                                             Location permission denied / not available on emulator/device:nearest features fail or crash                                             |         Technical          |         M          |       H        |    P1    |
|                                        Deep links are wrong/outdated (Sheffield.gov.uk pages change; TSY link patterns vary): demo links fail                                         | External/Client dependency |         M          |       H        |    P1    |
|                                             Team is new to Flutter → slower delivery, bugs, inconsistent state management or architecture                                              |      People/Technical      |         H          |       M        |    P1    |
|                                        Merge conflicts / inconsistent structure (multiple people touching models/repos/screens) slows progress                                         |      Process/Planning      |         M          |       H        |    P1    |
|                                                Accessibility MUSTs not met by demo (text scaling, contrast, semantics, simple language)                                                |       Quality/Client       |         M          |       H        |    P1    |
|                                                              Over-scoping the sprint: unfinished features and weak demo                                                               |      Process/Planning      |         H          |       M        |    P2    |
|                                     External apps not installed / Google Maps link doesn’t open cleanly on some devices: navigation feels broken                                      |     Technical/External     |         M          |       M        |    P2    |
|                                                            iOS testing/signing issues reduces confidence in “iOS & Android”                                                            |         Technical          |         M          |       M        |    P2    |
|                                                         Too much time spent polishing UI, not enough end to end working flows                                                          |          Process           |         M          |       M        |    P3    |
---

## Step 2: Mitigation & Spike Stories

For high-priority risks, decide how you will reduce or manage them.

|                  Risk                  |                                                            Mitigation Action                                                             | Spike Story Needed? (Y/N) |         Owner         |
| :------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------: | :-------------------: |
| Offline datasets inaccurate/incomplete |   Define one schema per dataset + create small curated v1 datasets (20–50 items) + add validation (required fields) + log invalid rows   |             Y             | Zahra + Alex + Amaani |
|      Location denied/unavailable       | Implement graceful fallback: use Sheffield city-centre coords; show message “Turn on location for nearest results”; never block browsing |             N             |     Amaani + Alex     |
|            Deep links fail             |       Create a single LinkService + store URLs in one place; test top 10 links on Wed; add fallback “copy link” / open in browser        |             Y             |      Joy + Zahra      |
|       New to Flutter slows build       |              Keep architecture simple; agree a folder convention + state approach; pair-program 1 hour/day on hardest parts              |             N             |         Zahra         |
|   Merge conflicts/inconsistent code    |                 Small PRs, WIP limit, code owner per feature; shared models/ changes coordinated; enable formatting/lint                 |             N             |         Zahra         |
|       Accessibility MUSTs missed       |     Add “Accessibility DoD” checklist to every card; build settings (text size/contrast) early; semantics during development not end     |             N             |     Joy + Shahnaz     |
|              Over-scoping              |                        Freeze scope Thursday 3pm; prioritize demo flow; placeholders allowed for non-core content                        |             N             |         Zahra         |
|      Google Maps deep link issues      |            Use standard geo/https links; if Maps app not available open browser map instead; test on at least 2 devices/sims             |             Y             |    Alex + Shahnaz     |
|               iOS issues               |                               Mid-sprint iOS smoke test (Wed); if blocked, demo Android and note iOS plan                                |             Y             |         Zahra         |

--- 

## Step 3: Review & Decisions

Discuss and agree as a team:

- **Risks we will actively work on this sprint:**
  -Dataset quality + schema consistency (so nearest + filters work) 

  - Deep link reliability (council/TSY/Google Maps) 

  - Merge conflict prevention + agreed structure 

  - Accessibility baseline built-in from Day 1 

- **Risks we will monitor:**
  
  - Location permission edge cases (denied/offline/emulator) 

  - Over-scoping (protect demo slice) 

  - iOS smoke test (midweek) 

  - Any issues with tech stack i.e. Flutter & Android studio 

- **Risks we accept for now:**
  
  - “Live updates” are placeholders + links (no real-time feeds) 

  - Multi-language is framework + 2 languages only in Sprint 1 

  - Any missing pricing/occupancy data will show “Not available” clearly 

---

> Agile teams reduce risk by learning early, communicating often, and acting deliberately.
