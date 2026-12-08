---
status: accepted
---

# 0030: Take the article links out while the website blocks them

Date: 2026-12-08

On the Frontier website the game's links to the AI assurance article and the Data Science & AI
page are blocked, so a player who clicks one gets an error screen. Until the website has a
permanent fix, the game has no outside links: the red "Find out more about AI assurance" button
(the scoreboard button on a desktop and the header pill on narrower screens) and the end screen
panel with "Read the article" and "Data Science & AI at Frontier" are gone. This pauses ADR 0029.

## Consequences

Only `index.html` changes. The styles for the button and the panel stay in `paper.css` and
`style.css`, so reverting this change brings the links back as they were once the website lets
them through.
