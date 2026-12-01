# Timebox Focus Timer

Give one useful task a clear time limit, focus, then review what happened.

[Open the timer](https://yantm.github.io/timebox-focus-timer/) · [Download the project ZIP](https://github.com/YanTM/timebox-focus-timer/archive/refs/heads/main.zip) · [Open the Colab notebook](https://colab.research.google.com/drive/19yGaTd7uRKXpdgV2VQMIYHU12Wwp5ED6)

## Start a timebox

1. Enter a concrete task result and choose **1–480 planned minutes**.
2. Choose **Soft** or **Hard**, then press **Start timebox**.
3. In **Soft**, use **Pause / Resume** when needed. In **Hard**, the session keeps a fixed ending without pause or extension. Both modes let you finish early.
4. At the deadline or after **Finish**, review **Planned**, **Focused**, and **Variance**. Choose **Completed**, **Partially completed**, or **Not completed** before setting up the next timebox.

Soft sessions also offer **Add 5 min** from Review. The current plan includes added time; the original plan remains available in the review note. This standalone demo limits the extended total to 24 hours.

Focused time excludes pauses and time spent deciding in Review. Variance is focused time minus planned time. There are no automatic breaks or automatic next sessions.

## Use it online or offline

Open the live timer above, or download the ZIP, extract it, and open `index.html` in a browser with JavaScript enabled. The page contains its HTML, styles, icon, timer logic, and synthesized completion sound. It needs no installation, account, build step, runtime dependency, or local server.

Keep the page open while using the timer. Its absolute deadline catches up after browser background throttling. **Test sound** checks the short demo beep; playback still depends on the browser's audio policy. The visual Review works when sound is unavailable.

The [Colab notebook](https://colab.research.google.com/drive/19yGaTd7uRKXpdgV2VQMIYHU12Wwp5ED6) provides the same timer in a notebook output and as a standalone HTML download.

## Data and limits

The session stays in this page's memory. Reloading or closing it clears the current session. There is no session history, persistent storage, account connection, analytics code, or network synchronization. The timer sends no task titles or outcomes to a server.

External links open separate websites:

- [Timebox Planner](https://timeboxplanner.com/app/?utm_source=github_pages&utm_medium=referral&utm_campaign=tb_focus_timer) for the full planning workflow.
- [The practical timeboxing guide](https://sites.google.com/view/timebox-planner-guide/how-to-plan-your-day) for a realistic day-planning example.

## Source and validation

[`index.html`](index.html) is the complete standalone source. The pure state machine is marked `TB_TIMER_CORE_BEGIN` / `TB_TIMER_CORE_END`; the remaining script is an instance-scoped browser adapter. Inline scripts must be permitted by the hosting page's content security policy.

This distribution preserves the tested timer core and styles from the published Colab version. Presentation changes are the **Standalone timer** label, the `github_pages` referral source, and the modification notice. The canonical Colab source SHA-256 is `0aefa616cc6ed06028e9431a7e1a2bc05d058215262c4e8742da1ef261ae62da`.

Regression coverage comprises 27 injected-clock core checks and 17 DOM-adapter checks. Covered cases include delayed callbacks, pause exclusion, early Finish followed by extension and pause, Hard-mode restrictions, outcome gating, displayed time arithmetic, one completion beep, direct-click and Enter activation in a restricted iframe, instance cleanup, and back/forward-cache recovery. The distributed core and stylesheet are checked against that canonical source.

For static hosting, serve this directory as a website. There are no asset paths, environment variables, secrets, backend endpoints, or framework builds to configure. `.nojekyll` keeps GitHub Pages serving the files directly.

## Origin, changes, and license

This work adapts the standalone browser timer published in the [original Web Blocker Colab notebook](https://colab.research.google.com/drive/1AGea57NQK1xq4mbu0k85ncDP2CIyXQLR), with provenance checked against the public [Web Blocker Focus Timer repository](https://github.com/YanTM/web-blocker-focus-timer).

The upstream repository uses **Apache-2.0**, not MIT. Its full [`LICENSE`](LICENSE) and upstream [`NOTICE`](NOTICE) are retained verbatim. The historical statements in that NOTICE describe the upstream Web Blocker distribution.

**Timebox changes, 2026-12-01:** replace the fixed work/break cycle with one named task, configurable duration, Soft/Hard behavior, and explicit Review; apply Timebox's canonical visual style and icon; retain isolated deadline timing and local sound handling. This source distribution also uses Apache-2.0. The source license does not grant additional trademark rights.
