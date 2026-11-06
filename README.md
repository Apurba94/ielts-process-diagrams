# Task 1 Process Diagrams

Describe processes such as recycling glass or making tea, with sequencing language and the passive voice.

Part of the [IELTS Study Suite](https://github.com/Apurba94/ielts-study-suite): 100 free study apps for IELTS. This one is for the IELTS Academic test. It works offline, as a Windows program or in the browser.

## Download and run

- **Windows:** download `Task 1 Process Diagrams.exe` from the [latest release](https://github.com/Apurba94/ielts-process-diagrams/releases/latest) and open it. Nothing to install. It opens in its own window and saves your progress in your user folder.
- **Browser:** open it online in the suite's web edition at https://ielts-study-suite.vercel.app/apps/ielts-process-diagrams/ . Progress stays in that browser.
- **From source:** `python launcher.py` (Python 3.10 or later, no packages needed).

## What it does

Process diagrams ask you to describe how something is made or how it happens, step by step. Man-made processes are usually described in the passive (the clay is dug), and natural ones in the active (water evaporates). Six original processes, from making bricks to the water cycle, with ordering practice and timed writing.

Sections: Order, Write, Language, Progress, About.

## How to use it

1. In **Order**, put the stages of a process in the right sequence.
2. Learn the sequencing language and the passive in **Language**.
3. In **Write**, describe a process in at least 150 words, starting with an overview.

## Good to know

- All questions, passages, recordings and definitions were written for this suite. None are official IELTS questions. For official practice, use the materials on ielts.org and from the test partners.
- It follows IELTS as delivered on computer in 2026. Formats change, so check ielts.org before your test.
- Listening uses the voices installed on your computer, which sound less natural than real test recordings.
- Feedback on writing and speaking counts what a program can count honestly, such as length and linking words. It is not an IELTS band score. Band conversions for Listening and Reading are approximate.
- Not endorsed by or affiliated with the British Council, IDP or Cambridge University Press & Assessment. IELTS is a registered trademark of its owners.

## For developers

The app is plain HTML and JavaScript in `web/`, run by a small Python launcher that serves it on 127.0.0.1 only and needs a secret token for saving. Tests: `node --test "tests/*.test.js"` (29 tests) and `python -m unittest discover -s tests`. Build the .exe with `python build_exe.py`.

Built with AI assistance (Claude Code). MIT licence. By JANIN A APURBA.
