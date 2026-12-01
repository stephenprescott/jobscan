# Changelog

## 0.1.6
- Apply clicks reach the jobscan session more reliably. The Claude desktop app currently pauses an idle session, which stops it hearing the board; the session now keeps a nightly recurring keep-alive timer (re-created on its next turn after a restart or a cleared conversation) and re-takes the board watch if it was lost (at most once a day).
- Corrected board advice: press Apply on the board in Chrome. A board opened on its own inside the desktop app may not be able to wake the session (the click still queues).
- Apply waits for the batch of gap questions before building. If the question card can't open, it sends a notification, asks in chat, and waits. The tracker now records `Built` and `Form ready`, so a later session doesn't redo finished work.
- Optional, asked once after this update (at the end of a turn you typed): a 15-minute Apply launcher (backup for clicks that don't wake the session; alerts at most once per click) and a daily reset that clears the session's conversation each morning to keep it short. The reset needs one permission line the user adds themselves (Claude never writes permission rules, and never overwrites an existing settings file); its task skips a late run so it can't clear the session mid-day.
- New config keys: `session_id`, `apply_launcher`, `daily_reset`.

## 0.1.5
- Tailored resumes no longer create a Claude Doc. The resume is written to a local source file (`working/resumes/YYYY-MM-DD_Company_Role.html`) and built to the PDF from there; `/jobscan:apply` deletes the source file when the job is marked applied or skipped. The PDF stays.

## 0.1.4
- The board shows when jobscan last ran ("Last ran: Sun, Nov 29, 12:14 PM (12:00 run, 2 new)"), so an empty list reads as "no new jobs", not "the scan didn't run". Every scan records itself in the board's `meta/lastRun` doc, even with no new jobs or a failure.
- Board version 0.1.4 (boards republish themselves).

## 0.1.3
- Apply runs end to end: an Apply click is the go-ahead, so a failed filter or low tier is mentioned once and the job is built anyway; it stops only for a sign-in, a consent, a sensitive answer or Submit, or a hard conflict on the form (e.g. relocation).
- Batches: several queued jobs are read first, asked about in one batch of questions, and filled in order of urgency, with every apply page opened early so the user can sign in to all at once.
- A cover letter is built whenever the form has a cover-letter field, not only when it's required.
- The board's wake-up comment tells claude.ai's own chat (which receives clicks made in a web browser) not to start the job, and the jobscan session takes over any job another Claude started.
- Form tips for Workday, Oracle, UKG, SuccessFactors and Infor, and a list of answers always left for the user.
- Board version 0.1.3 (boards republish themselves).

## 0.1.2
- Apply always works: pressing Apply saves the job to a queue on the board ("Queued · 2nd in line") before anything else, and the jobscan session works the queue oldest-first, so no click is lost while the session is busy, closed or restarting.
- Boards update themselves: the next scan or Apply after an update republishes the user's board (same link, all jobs kept), tracked by `board_version`.
- Setup tells users to open the board in the Claude desktop app: in a web browser, Apply's wake-up goes to claude.ai's own chat instead of the jobscan session.
- Board: the fit bar only narrows "To review" (shortlisted, queued, applied and skipped jobs always show and count); pay sort compares annual dollars across "$137K", "$120,000" and hourly formats.
- Scan: starts Chrome itself when it isn't open; asks the user to clear a site's "verify you are human" check and retries that site last; follows LinkedIn's "Apply on company website" to store the employer's own URL, never a search page; people-management must-haves count only with confirmed experience; tag-like concerns go in `flags`.

## 0.1.1
- Fresh-install fixes: README Chrome test uses `createIfEmpty: true`; `data_folder` written in single quotes or forward slashes (double quotes break on Windows paths); Claude Docs check says when it passes.
- Years filter compares a posting's years in a named area with the user's years in that area.

## 0.1.0
- End-to-end test fixes: Chrome test uses `createIfEmpty`; read-only checks need no yes; resume answers kept in the progress log until the doc exists; batched open questions per job and for Direction; headline rule for step-up targets; target-company search links tested before saving; scheduled task checks for an existing `jobscan` task; board copied to the scratchpad and retitled before publishing; Built In searched remote-only; hourly-posted full-time roles compared at x 2,080; typed /apply marks the board card; "covered" requirements must trace to a fact; cover-letter template; drug-test consent asked separately; Workday sign-in pause and "continue".
- First version: setup interview with an honest base resume builder, job scan with configurable sources and window, Jobscan Board, /apply driven by per-tier settings, resume tailoring and PDF builder.
