# Basketball Analytics

A coaching analytics app for a high-school varsity boys basketball team. Students log every game live from the bench, and the app turns that event log into game reports, season dashboards, practice tracking and editable Word reports for the coaches.

![Games home](screenshots/01-games-home.png)
*Games home: record, last five, scoring averages, the next game with its three entry points, and every result with its review status.*

## Overview

High-school coaches rarely get more than a box score. I built this app so a varsity staff gets the kind of analysis college programs have: shot charts, lineup ratings, points per possession by play and by defense, game flow with scoring runs, and practice data tied to game results. It is built for a real season of about 12 games and 30 practices.

Three kinds of users share it. Student managers log games ("logger" role) on a tablet at the scorer's table. Coaches use the live coach view during games and the reports after them. An admin manages the roster, schedule and branding. The rule the whole app follows, as stated on its methodology page: students record what happened, and the software works out what it means. Every number is recomputed from the raw event log, so fixing one event during film review corrects every metric that depends on it.

Two parts of the app lean on Claude. A manager can log a game by speaking the plays, not just tapping or typing them, so logging keeps up with live play and the manager can watch the floor instead of the tablet. And the coach view turns the running numbers into a plain-language in-game read: what is working, what is not, and the strengths, weaknesses, opportunities and threats for both teams.

Player names in every screenshot and report on this page were replaced with jersey numbers ("Player 23"), because the players are minors.

This repository holds the documentation, pictures and sample files. The source code is not included.

## Architecture

```mermaid
flowchart LR
  logger["Logger on a tablet<br/>taps become events"]
  logger -->|"batched, retryable"| api
  subgraph srv["Remote server (Tailscale-only)"]
    api["FastAPI<br/>app + JSON API"]
    log[("Event log<br/>one source of truth")]
    calc["Recompute engine<br/>possessions, lineups,<br/>ratings, runs"]
    api --> log --> calc
  end
  claude["Claude<br/>voice and text logging,<br/>in-game read, halftime brief"]
  api <-->|"approve before it counts"| claude
  calc --> coach["Coach view (live)"]
  calc --> reports["Reports built in the browser<br/>.docx / .xlsx, same charts"]
```

*Every number is recomputed from one raw event log, so correcting a single event during film review fixes every metric that depends on it.*

## Walkthrough

### Games: the season at a glance

*Pictured at the top of this page.*

The home page is the schedule. The next game has three ways in: **Log stats** (the live tap logger), **Log by text** and **Coach view**. Each finished game shows where it is in the review process (Reconcile, Film review, Verified, Locked) and links to its report. Only Verified and Locked games count in the official season numbers.

### Game report

![Game report summary](screenshots/02-game-report-summary.png)
*Game report summary: score by quarter, what worked and what hurt us, each item backed by numbers (names replaced).*

The report opens with what a coach wants first: the result, the score by quarter, and a short list of what worked and what hurt, each with the number behind it ("16 turnovers led to 27 points for the opponent"). Tabs below hold the detail: Players, Lineups, Shots, Game flow, Offense, Defense, Possessions and Export. The **Download Word report** button produces the .docx described under [Reports](#reports-the-word-documents).

#### Shot chart

![Shot charts](screenshots/03-game-shot-chart.png)
*Shot charts for both teams: every located make and miss on the half court, with zone-by-zone makes, attempts and percentage.*

Every shot the logger tapped on the court appears here, ours and the opponent's: a dot is a make, an x is a miss. The zone table under each court ranks areas by volume, so "2/11 from the left wing 3" stands out right away. The footer shows how many shots were located. If fewer than 60% were, the app shows a warning and turns off zone-based coaching alerts.

#### Game flow

![Game flow](screenshots/04-game-flow.png)
*Game flow: point differential over time with scoring runs shaded, and each run explained by the substitution or defense change just before it.*

The margin line shows who led and by how much. Markers along the bottom show defense changes, substitutions and timeouts. Scoring runs are shaded and listed with what happened just before them. In this game that was "opponent 15-2 run ... just after switching defense", which is exactly the question a coach asks on the bus home.

#### Offense by play type

![Offense plays](screenshots/05-game-offense-plays.png)
*Offense tab: each called play ranked by points per possession, with sample-size warnings.*

The logger tags each possession with the play called, so the app can rank plays by points per possession. Bars with stripes and faded rows mark small samples. Clicking a play opens it in place without leaving the page.

<details>
<summary><b>Film review: fixing the log</b></summary>

![Film review queue](screenshots/07-film-review-queue.png)
*Film review: the review queue with errors and flagged events, the selected event in context, who was on court, and correction fields (names replaced).*

Live logging is never perfect, so every game goes through review before it counts. The queue lists validation errors (for example, the logged score does not match the official book) and events the loggers flagged ("Was his foot on the line? Maybe a 2"). Picking an item shows the plays around it, who was on the floor, and the fields to correct it. A **Box-score check** page compares the logged totals with the official scorebook, player by player.

</details>

### Coach view

![Coach view](screenshots/09-coach-view.png)
*Coach view during a game: score, clock, fouls and timeouts, the biggest opportunity right now, and the good and bad news cards Claude reads from the live numbers.*

This is the view the head coach keeps open on the bench. It updates from the live log and puts the biggest opportunity at the top, here "Protect the ball", with the current number, the season average, why it matters and a concrete coaching focus. Claude turns those live numbers into the in-game read: what is working, what is not, and the strengths, weaknesses, opportunities and threats for both teams, including which of our defenses is working. A second tab shows opponent data, and a halftime view adds a written halftime brief Claude builds from the first-half data.

### Season dashboard

![Season overview](screenshots/10-season-overview.png)
*Season dashboard: record, net rating, ORtg/DRtg, pace, and per-game trend charts against the season figure.*

The season page answers "are we getting better?": one dot per game for net rating, true shooting, turnover rate and opponent eFG%, each against the season line. A switch adds games that are not yet verified. Further down are the four factors, the team profile and a game log.

![Season players](screenshots/11-season-players.png)
*Season players: one card per player with points, TS%, on-court +/- and minutes, sortable full stat table below (names replaced).*

#### Lineup ratings

![Five-man lineups](screenshots/12-season-lineups-5man.png)
*Lineup ratings: five-man units ranked by on-court net rating, with sample-size labels.*

![Three-man combos](screenshots/13-season-lineups-3man.png)
*Switching to 3-man combos re-ranks the cards by the same rules.*

Lineups come from the substitution events, so the app knows exactly who was on the floor for every possession. Only units with 40 or more possessions are ranked, and the cards are labeled "team context" because they describe a group, not one player. Coaches can switch between 5-man, 3-man and 2-man groups, between cards and a table, and set a minimum minutes filter.

#### Offense and defense efficiency

![Season offense](screenshots/14-season-offense-play-types.png)
*Season offense: points per possession for every play type, ranked, with the team average as a tick.*

Over a season these become planning tools: which sets to run more, and which defenses actually hold opponents under a point per possession.

#### Season Intelligence

![Season Intelligence](screenshots/16-season-intelligence.png)
*Season Intelligence: the most consistent strengths and the most common pain points across all games, with severity labels.*

This page looks for patterns that keep showing up ("second-chance points allowed: 19 per 100 possessions, in 11 of 12 games") rather than one-game noise. Its tabs cover trends, offense, defense, players, lineups, practice-to-game transfer and opponent context.

### Players

![Player profile](screenshots/17-player-profile.png)
*Player page: game and practice attribute profiles side by side (scoring, shooting, playmaking, ball control, defense, rebounding, athletic impact).*

![Compare players](screenshots/19-compare-players.png)
*Compare players: pick two players and their attribute profiles overlay on one radar (names replaced).*

Each player gets a game profile and a practice profile on the same scale (50 is team average), so a coach can see whether practice performance carries into games. The Season / Last 3 / Last 5 switch shows form. Compare puts two players on one radar on purpose without a combined score, because a player can lead one category and trail another.

### Logging stats live

The logger is built for a student on a tablet: big targets, few taps, and nothing lost if the Wi-Fi drops. Every tap is saved on the device first and sent to the server when it can be.

![Logger offense grid](screenshots/22-logger-offense-grid.png)
*Live logger during a period, offense side: both fives on court, team fouls and timeouts, and large tap targets for shots, fouls and turnovers (in-game state simulated in the browser; nothing recorded; names replaced).*

Across the top are the Offense/Defense switch, the game clock, the play and defense currently being run, and the score. Below are both teams' players on the floor (tap one to substitute), then the action buttons. Undo, Substitution, Opp sub, Timeout and the full event list sit at the bottom.

**How a shot is recorded**, step by step:

![Shot location](screenshots/23-logger-shot-location.png)
*Tapping 2PT Made opens the half court: tap where the shot was taken (the lit area is inside the arc; simulated game state, nothing recorded).*

![Outside the arc](screenshots/24-logger-shot-outside-arc.png)
*A tap outside the arc for a 2PT shot is caught: record it as a 3PT make or keep it as a 2 (simulated game state, nothing recorded).*

![Pick the shooter](screenshots/25-logger-pick-shooter.png)
*Next the logger picks the shooter from the five on court; the assist prompt follows (simulated game state, cancelled here, nothing saved; names replaced).*

The spot from that tap is what feeds the shot charts, the zone tables, the heat maps and the "hot spot" lines in the reports. Turnovers and steals get a location the same way, which builds the turnover maps.

To show the in-game screens without touching real data, the game's state was simulated inside the browser for these screenshots. Every dialog was cancelled, and the session could not send any change to the server.

#### Log by text or voice

As an alternative, or next to the tap logger, a manager can type what happened in plain words, or speak it: the app transcribes the voice into the same box. Either way Claude turns each batch into events, and the alerts panel lists anything it could not work out. Speaking is the fast path during live play, since the manager can call the action without looking down. Text and voice plays enter the official log only after approval, and when more than one mode is used the app shows what one of them missed.

<details>
<summary><b>Practice</b>: sessions, heat maps and drill history</summary>

![Practice history](screenshots/27-practice-history.png)
*Practice history: every practice with its drills, plays and defenses run.*

![Practice overview](screenshots/28-practice-overview.png)
*Practice overview: team, individual and drill sections with headline numbers, plus Practice Report and Excel downloads.*

Practices are logged with the same tap-based approach, drill by drill. The overview groups the results into team data, individual data (box scores, attribute profiles, practice RAPM, APEI, leaders) and drill data (Louisville, end-of-practice free throws, time per drill, skills trained).

![Team heat maps](screenshots/29-practice-heat-maps-team.png)
*Practice heat maps for the whole team: where we score, where we miss, where we turn it over and where we steal it.*

</details>

<details>
<summary><b>Reference pages and setup</b></summary>

![Methodology](screenshots/34-methodology.png)
*Analytics methodology: how every number is defined, starting with the principle that all numbers are recomputed from the raw event log.*

![Data explorer](screenshots/36-data-explorer.png)
*Data explorer: every chart's query with its SQL, purpose and rows.*

![Team roster](screenshots/37-team-roster.png)
*Team setup roster: varsity, practice squad and middle-school players with game and practice numbers (names replaced).*

The reference pages keep the numbers honest. The methodology page defines every metric and states its limits: a high-school season is about 800 possessions per side, so most splits are prompts to watch film, not proof. The metric audit lists the 59 metrics with how much each depends on teammates and on sample size, and marks the ones that need a "team context" label. The data explorer shows the SQL behind every chart. Team setup covers the roster, schedule, branding, user roles and seasons, and every change is recorded in an audit log.

</details>

## Reports: the Word documents

The app produces three kinds of editable Word (.docx) report. All of them are built in the browser from a single report call to the server. That server response already contains every number, comparison and sentence, and the browser only lays it out, adding the app's own charts as pictures. The files below are anonymized copies: the app generated them with jersey numbers in place of names, "Home team" and "Opponent A", "Opponent B" and so on in place of the schools, and game and week numbers ("Game 10", "Week 7 Thu") in place of dates, so none of these appear in the text or in the chart images.

The page images below are the Word files converted to PDF by LibreOffice and rendered page by page, so they keep the real page layout, styling, headers and chart placement. Each report also has a PDF next to its .docx, and every page image is in [`reports/pages/`](reports/pages).

![Practice season page with the weekly report menu](screenshots/32-practice-season-report-weeks.png)
*Practice season page with the Season Report menu open: pick a Monday-to-Friday week to download its Word report.*

### Game Report (one per game)

Files: [`Game_Report_1_loss.docx`](reports/Game_Report_1_loss.docx) ([PDF](reports/Game_Report_1_loss.pdf), 34 pages, a 60-62 loss) and [`Game_Report_2_win.docx`](reports/Game_Report_2_win.docx) ([PDF](reports/Game_Report_2_win.pdf), 38 pages, a 53-45 win). Downloaded with the **Download Word report** button on the game page.

Contents, in order: Game at a Glance (final, shooting splits, rebounds, turnovers, kills, top scorer, top APEI) with key takeaways and a linked table of contents. Then "Where they beat us / where we beat them" bar charts, score by quarter and by half, tonight vs season average for every team stat, the game flow margin chart with scoring runs, team shooting with both shot charts, offense by play, defense by scheme, lineups, minutes, APEI leaders, the box score with stat leaders, and a metric key. It ends with **one page per player**: box score, tonight vs that player's season average, APEI, a personal shot chart, attribute profile and court time.

Why a coach uses it: it is the postgame meeting in one file. The first page says what decided the game. The comparison tables show whether it was an outlier or a trend. The player pages can be handed or emailed to each player, and because it is a Word file the staff can add notes before sharing it.

![Game report, page 1](reports/pages/Game_Report_1_loss-p01.png)
*Game Report page 1: game at a glance, key takeaways and the linked contents (names replaced).*

![Game report, page 2](reports/pages/Game_Report_1_loss-p02.png)
*Where the opponent beat us and where we beat them, area by area, with a bar chart and a detail table for each.*

![Game report, page 6](reports/pages/Game_Report_1_loss-p06.png)
*Game flow: the score margin over the whole game, and each scoring run with what changed just before it.*

![Game report, page 7](reports/pages/Game_Report_1_loss-p07.png)
*Team shooting: both shot charts on the half court, with makes, attempts and FG% by area.*

![Game report, a player page](reports/pages/Game_Report_1_loss-p27.png)
*One of the per-player pages: box score, tonight vs season average and APEI. The next page has the player's own shot chart and attribute profile (names replaced).*

### Practice Report (one per practice)

File: [`Practice_Report.docx`](reports/Practice_Report.docx) ([PDF](reports/Practice_Report.pdf), 53 pages). Downloaded with **Practice Report** on a practice overview or All data page.

Contents: Practice at a Glance (time, tracked players, field goals, live possessions, top APEI, top practice RAPM) and key takeaways. Then what we worked on (time by drill chart), offensive plays and defenses practiced, the practice timeline, team shooting with a team shot chart, Louisville results by stage, pressure free throws, player court time, APEI and practice RAPM leaders, the team box score and a metric key. It ends with one page per player: box score, APEI drill by drill as a line chart, shot chart, attribute profile, participation and their own timeline.

Why a coach uses it: practice effort and execution become measurable. The staff can see who shot well under fatigue, which drills used the time, and which player is trending down drill by drill, then plan the next practice from it.

![Practice report, player court time](reports/pages/Practice_Report-p08.png)
*Practice Report: player court time, split into offense, defense, triangle trap and time on the court between possessions (names replaced).*

### Weekly Practice Report (one per Monday-to-Friday week)

File: [`Weekly_Practice_Report.docx`](reports/Weekly_Practice_Report.docx) ([PDF](reports/Weekly_Practice_Report.pdf), 42 pages). Chosen from the **Season Report** week list on the practice season page.

The same document as the Practice Report, built over a whole week instead of one day. It adds a practices-this-week table, field goals by practice, triangle trap competition results and week totals for every player.

Why a coach uses it: a weekly summary for the head coach or athletic director, and a way to see whether the week's focus (for example ball pressure) shows up in the numbers.

![Weekly practice report, page 1](reports/pages/Weekly_Practice_Report-p01.png)
*Weekly Practice Report page 1: week at a glance and key takeaways (names replaced).*

### Other exports

- **Excel workbooks** (.xlsx) for one practice or one practice week, from **Download Excel**. They have four tabs: a one-page Coach Dashboard, All Data (every number as grouped tables), Raw Data (the event log, player by drill, and drills as Excel tables) and Visuals (a filterable picture gallery). The workbook runs its own validation, and any failed check is shown on the dashboard. The originals contain real names and are kept private.
- **CSV exports** on every game's and the season's Export tab: raw events, possessions, substitutions, lineup stints, player and team game stats, play results and defense results. They are plain downloads that open in Excel or Google Sheets.

## How it works

- **Data model.** Everything comes from one event log: shots with court coordinates, rebounds, turnovers with location, fouls, substitutions, lineup confirmations, timeouts and the play or defense in use. Possessions, lineups, ratings, shot zones, runs, "kills" (three stops in a row) and the player metrics are all computed from it. Nothing derived is stored as truth.
- **Live logging.** Each tap becomes an event with a client-generated ID and is first saved in the browser's local storage. Events are sent to the server in batches that can safely be retried, and the logger regularly checks back with the server and reconciles its view with the server's copy. A refresh or a Wi-Fi drop loses nothing.
- **Game lifecycle.** Scheduled, Live, Reconcile (box-score check against the official book), Film review (flags and corrections), Verified, Locked. Season analytics use only Verified and Locked games unless the user switches unverified ones on. Corrections keep a full audit trail.
- **Honest numbers.** Every advanced number is shown with its sample size and a confidence label. Team-dependent metrics carry a "team context" tag, and a metric audit page checks that the labels are right.
- **Reports.** The server writes the report content (numbers, comparisons, sentences). The browser draws the charts with the same court and chart code the pages use and builds the .docx (docx library) or .xlsx (ExcelJS) on the user's device. That is why the reports match the screens exactly.
- **AI features.** Three parts use Claude. Logging by voice or text: a manager speaks or types the plays and Claude turns each batch into events (these need approval before they count). The in-game read: Claude turns the live numbers into the coach view's plain-language take on what is working, what is not, and the strengths, weaknesses, opportunities and threats for both teams. And the halftime brief: a written summary from the first-half data.
- **Roles.** Logger (live entry, substitutions, undo and flag their own events), coach (live coach view, game and season analytics), admin (roster, verification, users).
- **Hosting.** The app runs on my remote server (reached privately over Tailscale, not part of the Proxmox cluster), on its own port, next to other self-hosted apps. Uploaded logos and player photos are stored on that server and are shown only to signed-in users. The pages are served with a strict content security policy (scripts and data only from the app itself).

## Tech stack

- Python backend with a JSON API. The analytics engine, report builders and chart datasets are written as SQL queries and Python.
- Plain JavaScript ES modules in the browser, with no framework or build step, plus hand-drawn SVG courts and charts.
- docx (Word reports), ExcelJS (Excel workbooks) and JSZip, all served locally.
- Claude for voice and text logging, the in-game coach read, and halftime briefs.
- Tailscale for private remote access.
