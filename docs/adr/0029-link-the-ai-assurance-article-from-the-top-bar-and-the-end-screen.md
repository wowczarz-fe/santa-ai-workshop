---
status: accepted
---

# 0029: Link the AI assurance article from the top bar and the end screen

Date: 2026-11-30

Frontier published the article the game was written for, "All I want for Christmas is AI that
delivers" (`https://www.frontier-economics.com/uk/en/news-and-insights/articles/article-i22602-all-i-want-for-christmas-is-ai-that-delivers/`).
The user asked for it to be one click away during play as well as at the end. Now a red button,
"Find out more about AI assurance" with an arrow, sits at the top of the play screen. The end screen's "Read the article" button points at the article instead of the Frontier
home page, and its offer line reads "Our game shows the challenges businesses face in realising
the benefits of AI. Find out more", with "Find out more" linking to the article. This replaces the
home page placeholder that ADR 0006 kept until the article had its own address. On 2026-12-01 the offer line became "Are the benefits of AI on your Christmas wish list? Read how to capture them, whilst minimising the risks", with no inline link, replacing the earlier wording.

## Consequences

Every article link opens in a new tab, so a running game is not lost. On a desktop 1200
pixels or wider the button sits at the right end of the scoreboard row, after the decision cue,
so the header keeps its single row of full-size buttons and the board stays where it was. Narrower screens show a short "AI assurance" pill on the header row instead.
