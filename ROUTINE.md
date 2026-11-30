# Daily refresh routine (late mornings)

Runs daily at 17:30 UTC (10:30 a.m. Pacific in daylight time, 9:30 a.m. in standard time) so each poll lands
the day after it is released (AVCA Mon, United Soccer Coaches Tue, USTFCCCA regional Tue / national Wed,
CWPA Wed). The late-morning time is for the NCAA NPI: NCAA posts it about 7:15 a.m. Pacific, Neil has it
read by hand after his 8:00 reminder, and this run then puts that day's release into the day's QUILL file
(one file per day, so an earlier run would always be a release behind). Most days nothing changes and the
run ends quietly.

You are refreshing the data behind the Biola Athletics "Rankings History" page
(https://athletics.biola.edu/sports/2026/9/30/rankings-history.aspx). The page loads
`docs/rankings-data.json` from GitHub Pages, so committing an updated file to `main` updates the
live page. **Never edit anything outside this repo. Never touch Sidearm.**

Read `SPEC-poll-archive.md` first. The standing rules:
- A ranking counts only if read from the published poll document itself. Never use rank numbers
  from Biola's schedules, box scores or tournament seeds. Never infer or guess a poll or a date.
- Past seasons are frozen. Only polls for seasons currently in progress (or just finished) are added.
- If anything is uncertain, leave it out and report it; do not publish a guess.

## Steps

1. **Find what's new.** For each sport with a poll archive in `polls/`, look at the latest
   `release_date` per division for the current season. Sports in season (by month):
   Aug-Dec: volleyball, men's/women's soccer, men's water polo;
   Nov-Mar: men's/women's basketball; Jan-May: women's water polo;
   Feb-Jun: baseball, softball, men's/women's tennis.
   Official sources, current division only (Biola is NCAA Division II since 2019):
   - Volleyball: AVCA NCAA DII Coaches Top 25 (avca.org)
   - Soccer: United Soccer Coaches NCAA DII national Top 25 (unitedsoccercoaches.org)
   - Basketball: NABC DII Coaches Poll (men), WBCA DII Coaches Poll (women)
     NABC men's poll: read https://campus.mst.edu/athleticsarchives/hoops/d2basketball/fr-bbpoll.htm
     (a frame inside bbpoll.htm; curl reads it; header "NABC Coaches Poll (<weekday>, <date> -- Regular
     Season Poll #<n>)", Top 25 with points + "Others receiving votes"). It shows ONLY the current poll and
     is replaced each Tuesday, so archive it on every run in which its date is not yet in the file
     (week = "Week <n>", source_url = the bbpoll.htm page). Per-release PDFs (athleticarchives/Polls/NABC
     Rankings-<Mon><dd><yyyy>.pdf) existed through 2025-26 but not for 2026-27; use one if it appears.
   - Baseball: NCBWA NCAA DII poll; Softball: NFCA NCAA DII Top 25 (nfca.org)
   - Tennis: ITA NCAA DII team rankings (wearecollegetennis.com)
   - Water polo: CWPA / ACWPC national varsity poll (collegiatewaterpolo.org)
   Also NAIA polls for the same sports ONLY if a current-season NAIA series already exists in the file.
   **If a source can't be read** (blocked, empty page, script-rendered), never assume no new poll. On the
   first run after that poll's release day (see "When the polls come out" in sid-article-generation's
   recap-context/README.md; USTFCCCA skips some weeks) when the poll is still missing, list
   the sport and the exact poll URL (for AVCA: `https://www.avca.org/polls-awards/polls/?_season=<year>&_divisions=division-ii-women&_weeks=week-<n>`)
   in the email to Neil under "Needs a manual read (paste these links into Claude Code)".

2. **Add each newly released poll** to the right `polls/<sport>.json` exactly per the spec: every
   ranked team, `team_raw` exactly as printed, `receiving_votes`, `release_date` (the date the poll was
   published; if a source gives only a week label, use the date printed in the source and say so in
   `notes`), `source_url`, `confidence: "primary"`, a unique `poll_id` in the file's existing style.
   Append only; never edit or delete an existing poll. After adding, re-open each source and check
   the Biola line (and 3 other random teams) against your entry.

3. **Sports without a poll archive** (cross country, track & field, swimming & diving): check the
   current-season national/regional polls (USTFCCCA, CSCAA) for Biola.
   - **Swimming (CSCAA):** the NCAA Division II polls are a published Google Sheet, one tab per poll
     (tab names like "Preseason 2026", "October 2026"). Read the tab list from
     https://docs.google.com/spreadsheets/d/e/2PACX-1vTVK5j20kOB-fbcWrBDmnIg84VPoD3s0KhNtCIrdM4yxhNWSwT33CKXwK9y7BAXvoN1TLwC-KvL1wXY/pubhtml
     and each tab as CSV via `.../pub?gid=<gid>&single=true&output=csv` (men left, women right;
     "Also receiving votes" rows list points in parentheses). Confirm the sheet's header says
     "Division II" before using it. Source URL for rows: https://cscaa.org/top-25/
   - **Cross country / track (USTFCCCA) -- ALWAYS notify Neil (his standing request, 2026-10-08).**
     ustfccca.org blocks automated reads (Cloudflare), so Neil pastes the links and Claude Code reads them.
     Every run, read https://www.ustfccca.org/feed (it loads; post pages don't). For every item titled
     (NCAA, not NJCAA) "<year> NCAA DII Men's/Women's Cross Country (or Track & Field) National Coaches' Poll" or
     "... Regional Rankings" with a pubDate in the last 7 days, check whether its link appears as a
     `source_url` in data/current-season.json or data/xc-track.json, or in data/ustfccca-read.json (posts
     already read where Biola was not listed). Every link in none of those is missing:
     email Neil about it, even if nothing else happened in the run. Subject:
     "[Rankings routine] New USTFCCCA XC polls need a manual read". List each link on its own line with
     a plain label, e.g. "Men's national poll, Week 3 (Oct. 7): <link>", "Women's regional rankings,
     Week 3 (Oct. 6): <link>". Links with a pubDate in the last 30 hours go under "New"; older missing
     ones go under "Still waiting (reminder)", so a missed day is never lost. If the feed itself can't be
     read, say so in the email. Never guess a rank from a headline or teaser.
     **Backup check (the feed holds only the latest 15 posts, so a busy poll day can push one off):**
     the release dates are in sid-article-generation's recap-context/README.md ("When the polls come
     out"), and the links follow one pattern:
     https://www.ustfccca.org/<yyyy>/<mm>/featured/<yyyy>-ncaa-dii-<mens|womens>-cross-country-<national-coaches-poll|regional-rankings>-week-<n>
     (regional = the Tuesday date, national = the Wednesday; <mm> is the release month; week n = last
     archived week + 1). For every release date that has passed, if any of its four links is not archived,
     list it as above, marked "(expected link, built from the usual pattern)". The final and
     postseason editions may use other names; for those rely on the feed.
     When Neil pastes the links in Claude Code, the ranks are read there (a post without Biola goes into
     data/ustfccca-read.json). For each new appearance, append
   a row to `data/current-season.json` (create it as `{"rows": []}` if missing) with the same fields as
   the rows in `data/xc-track.json` (sport, season, era, poll, scope, region, week, date, rank, points,
   record_at_time, source_url, confidence "primary", notes). Skip if the row already exists.
   - **Swimcloud Dual Meet Rankings -- NEVER fetch.** swimcloud.com's robots.txt disallows Claude
     crawlers, so this routine never opens, curls or fetches any swimcloud.com URL. Swimcloud gave
     permission (Greg Earhart, 2026-11-17) to show them credited "Swimcloud Dual Meet Rankings" with
     the date; they update live and keep no in-season snapshots, so each read is a dated "As of" row
     in `data/swimcloud.json` (read by hand in Neil's Chrome; its `read_rules` say how).
     In season (Oct. 1 to the end of March), on the first run on or after each **Monday**: if the newest
     "As of" row in `data/swimcloud.json` for the current school year is 7 or more days old, list under
     "Needs a manual read (paste these links into Claude Code)" one line:
     "Swimcloud: read by hand (men's and women's dual meet rank, last read <date>):
     https://www.swimcloud.com/team/384/rankings/?page=1&event_course=Y&gender=F&rank_type=D&season=<N>"
     where N = (school-year start year) - 1996 (2026-27 = 30). On the first Monday in April, list instead
     "Swimcloud: read the year-end final" with the same link, until a "Final (year-end)" row exists for that
     season. This is a weekly reminder, not a reason to email on its own: send it only with a run that
     already emails, except on the first Monday run of each month, which emails it on its own.
     Never write a Swimcloud row yourself. The CSCAA DII Top 25 above stays as it is (Swimcloud sits beside it).

4. **NCAA regional rankings and the NPI.** `refresh.sh` runs `ncaa_regional.py`, which checks the
   NCAA.com Division II regional rankings pages and archives any release that still has a table there.
   Volleyball is not checked: its only DII regional ranking is the NPI (Neil, 2026-10-28), so its old
   regional page's 404 is not news and is never emailed. From 2026-10-12 the soccer pages redirect to `/d2/npi-rankings`, which only
   links to a stats.ncaa.org table. **This routine never opens stats.ncaa.org**: it blocks scripts and its
   terms forbid scraping. Those releases are read by hand (Claude in Neil's Chrome, when Neil asks) and
   recorded with `npi.py add`, into `npi/releases.json`.
   `refresh.sh` then runs `npi.py due`, which prints `NPI-READ-NEEDED <sport> <date> <NCAA.com link>` for
   each official release date (npi/schedule.json) from the last 7 days, before today, not recorded yet.
   **Email Neil every run that prints one**, even if nothing else happened, subject
   "[Rankings routine] NPI release to read", one line per sport and date, labeled plainly, e.g.
   "Women's soccer NPI, released Mon. Oct. 19: <NCAA.com link>", plus "Reply in Claude: read the NPI."
   Dates still listed from earlier runs go under "Still waiting (reminder)". `due` lists only dates 1-7
   days before today, so a release appears the morning after it is posted (Neil also has a calendar
   reminder on each release day). `NPI-REDIRECT` lines from `ncaa_regional.py` are expected and are
   not reported. Also report any `NEW release` line where Biola is ranked and any `NEEDS-MANUAL` line.

   **Run** `sh refresh.sh`. It re-scrapes recent games from athletics.biola.edu, joins games to
   polls, rebuilds the page data and runs `validate.py`.

5. **Review the join report** `polls/join-report.md` for the current season: any "Near misses" or
   "Loose matches" involving an opponent Biola played this season. If a near miss is clearly the same
   school (e.g. "Cal State LA" vs "Cal State L.A."), add an entry to `polls/aliases.json` under that
   sport (Biola's schedule name -> the poll's name) and rerun step 4. If it is not clearly the same
   school, do NOT alias it; list it in the report.

6. **Publish or stop.**
   - If `validate.py` passed (exit 0) and files changed: commit all changes to `main` with a message
     listing the polls added and the new verified games, and push. GitHub Pages republishes within
     minutes.
   - If validation FAILED, or you skipped anything uncertain: do not push. Commit nothing to main.
   - If nothing changed (no new polls or games): do nothing.

7. **QUILL recap-context feed.** Run `python3 recap_context.py`, which writes
   `recap/<academic year>/biola-recap-context-<today>.json`. The second repository in this session,
   `sid-article-generation`, is Eddie's QUILL data repo (pull it first). Compare the new file's facts with
   the newest `recap-context/<academic year>/biola-recap-context-*.json` there, ignoring `generated_at`.
   - **Facts identical:** publish nothing.
   - **Facts changed, no file for today yet:** copy the new file there (same filename), commit ONLY that
     one new file to `main` and push.
   - **A file for today already exists there** (an earlier run or a fix today): do not overwrite it.
     Eddie allows an in-place correction only before any recap has used the file, which this routine
     cannot check, so email Neil what differs instead.
   Rules from Eddie (recap-context/README.md, which is the contract; if the output would break it, stop
   and email Neil instead of pushing):
   - never edit or delete an existing file there except the same-day correction above (done by Neil/Eddie);
   - before pushing, run `git show --stat HEAD` and confirm the commit lists exactly that one added file;
   - no head-to-head series facts until Eddie confirms PR #135 is merged (recap_context.py omits them);
   - poll positions use `category: "poll"` and carry a `poll` name (recap_context.py adds it). QUILL
     retires a poll position on its own when that poll's next release is due, so a missing poll never
     leaves a wrong rank in a recap; it only leaves that sport without a rank until the next file.
   - a poll QUILL has no schedule for (any poll other than AVCA DII women, United Soccer Coaches DII,
     CWPA men's varsity, USTFCCCA DII XC regional/national, and the NCAA DII regional rankings / NPI for
     soccer and volleyball: `ncaa-d2-regional-soccer`, `ncaa-d2-regional-volleyball`) gets no `poll` field; list it in the email
     to Neil the first time it appears, with one example `source_url` exactly as the feed cites it (Eddie
     recognizes a poll by that page; he pulls release schedules himself). Add the `poll` name once
     Eddie lists it in recap-context/README.md.
   Commit the generated `recap/` file to this repo too (only when it was published).

8. **Email Neil** (neil.morgan@biola.edu) using the Gmail connector ONLY when there is something to
   report: the run could not complete (for example a source or athletics.biola.edu was unreachable),
   new USTFCCCA polls that need a manual read, NPI releases to read (`NPI-READ-NEEDED`, step 4),
   a failed validation, an uncertain item you left out, a possible alias, or a notable new ranking for
   Biola (Biola newly ranked or moving up 5+ spots). Subject starts with
   "[Rankings routine]". Keep it short: what changed, what needs him, links to the commit or report.
   Include `validate-report.md` content on failure. Do not email on quiet days. Manual-read requests for other sources go out once; USTFCCCA links (step 3) and `NPI-READ-NEEDED` lines (step 4) repeat as reminders until added (`npi.py due` itself stops listing a date after 7 days).
