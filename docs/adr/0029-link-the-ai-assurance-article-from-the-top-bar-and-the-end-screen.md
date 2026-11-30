---
status: accepted
---

# 0029: Link the AI assurance article from the top bar and the end screen

Date: 2026-11-30

Frontier published the article the game was written for, "All I want for Christmas is AI that
delivers" (`https://www.frontier-economics.com/uk/en/news-and-insights/articles/article-i22602-all-i-want-for-christmas-is-ai-that-delivers/`).
The user asked for it to be one click away during play as well as at the end. Now a red button,
"Find out more about AI assurance" with an arrow, sits in the top bar under Walkthrough and
Restart. The end screen's "Read the article" button points at the article instead of the Frontier
home page, and its offer line reads "Our game shows the challenges businesses face in realising
the benefits of AI. Find out more", with "Find out more" linking to the article. This replaces the
home page placeholder that ADR 0006 kept until the article had its own address.

## Consequences

Every article link opens in a new tab, so a running game is not lost. On a desktop the top bar
keeps its height: the header buttons shrink from 32 to 24 pixels and share it with the article
button in two rows, so the scoreboard, the decision cue and the board stay where they were. On a
phone the article button takes its own slim row under the title, which moves the play screen down
about 30 pixels.
