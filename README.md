# wisdomworkshop.io

The Wisdom Workshop website. Plain HTML, no build step. Netlify deploys the `main` branch automatically; every pull request gets its own preview link.

## Pages

| File | Address | What it is |
| --- | --- | --- |
| `index.html` | / | Homepage: the perMA, the practice, "Other ways in," voices, about |
| `perma.html` | /perma | The Personal Master of Arts |
| `perma-apply.html` | /perma-apply | perMA application |
| `perma-tracker.html` | /perma-tracker | perMA requirements and tracker |
| `art-of-living-beautifully.html` | /art-of-living-beautifully | The Art of Living Beautifully: course page and syllabus in one (Jan 27 – Mar 10, 2027). The creative process section lists the week dates too, so change them in both places. |
| `art-of-living-beautifully.png` | | Preview image shown when the course page is shared |
| `good-life-facilitation.html` | /good-life-facilitation | Good Life Facilitation: course page and syllabus in one (Nov 10 – Dec 18, 2026, complete) |
| `good-life-facilitation-week-1.html` | /good-life-facilitation-week-1 | Public sample of the Week 1 guide (Carl Rogers): three conditions, reading path, listening mirror, invitation |
| `good-life-facilitation-week-2.html` | /good-life-facilitation-week-2 | Public sample of the Week 2 guide (Heider, *The Tao of Leadership*): the three treasures, reading path, solo practices, invitation |
| `good-life-facilitation-week-3.html` | /good-life-facilitation-week-3 | Public sample of the Week 3 guide (Taylor, *Emergent Learning for Wisdom*): the spiral, reading path, solo practices, invitation |
| `good-life-facilitation-week-4.html` | /good-life-facilitation-week-4 | Public sample of the Week 4 guide (Stelter, third-generation coaching): three generations of coaching, reading path, solo practices, invitation |
| `emergent-learning-cycle.html` | /emergent-learning-cycle | "Where are you in the spiral?": a stand-alone self-assessment of the four phases of emergent learning, with practices and a reflection. Public. Linked from both Week 3 guide pages. |
| `helpful-listener.html` | /helpful-listener | The Listening Lab: a stand-alone quiz, "What kind of helpful listener are you?" Public. Linked from both Week 1 guide pages. |
| `circle/week-1-rogers.html` | /circle/week-1-rogers | Full Week 1 guide for participants and paid subscribers. Unlisted: not linked from any page, and `_headers` tells search engines not to index anything under /circle/. Anyone with the link can open it. |
| `circle/week-2-tao.html` | /circle/week-2-tao | Full Week 2 guide for participants and paid subscribers. Unlisted, like Week 1: not linked from any page, noindex. |
| `circle/week-3-emergent-learning.html` | /circle/week-3-emergent-learning | Full Week 3 guide for participants and paid subscribers, including Sean's map of the fourteen practices. Unlisted, like Weeks 1 and 2: not linked from any page, noindex. |
| `circle/week-4-third-generation-coaching.html` | /circle/week-4-third-generation-coaching | Full Week 4 guide for participants and paid subscribers: the five moves, witnessing questions, the Listening Lab (host a third-generation conversation), and process letter four. Unlisted, like Weeks 1–3: not linked from any page, noindex. |
| `circle/week-5-yalom.html` | /circle/week-5-yalom | Full Week 5 guide for participants and paid subscribers: "The twelfth chair," an interactive circle for placing moments on Yalom's eleven therapeutic factors (jump links `#circle` and `#factors`), key ideas, practices, and process letter five. Unlisted, like Weeks 1–4: not linked from any page, noindex. |
| `good-life-facilitation-syllabus.html` | /good-life-facilitation-syllabus | Forwards to /good-life-facilitation#syllabus so old links keep working |
| `world-philosophy.html` | /world-philosophy | World Philosophy Workshop (Fall 2026, complete) |
| `world-philosophy-apply.html` | /world-philosophy-apply | World Philosophy application |
| `writing-a-good-life.html` | /writing-a-good-life | Writing a Good Life |
| `privacy-policy.html` | /privacy-policy | Privacy policy |
| `welcome-gifts/` | /welcome-gifts/… | Welcome pages for each course |

Netlify serves `name.html` at `/name`, so link to pages without the `.html`.

## Naming a new course

One file per course, named for the course: `art-of-living-beautifully.html`. Keep the syllabus on the same page (a `#syllabus` section) so there's one place to update. When a course ends, leave its page up (old links keep working) and stop featuring it on the homepage.

## Each new season: homepage checklist

Course dates appear in several places on `index.html`. Change all of them together:

1. `<title>` and `<meta name="description">` at the top
2. The nav link "Next Workshop"
3. The hero: badge, the last sentence of the lede, the "Next doorway opens" line, the second button, and the note under it
4. "The Year" note ("Prefer to start smaller?…")
5. "Other ways in": move the featured card (`also-card feature`) to the new course and update the waitlist cards
6. The closing section ("The next doorway opens…") and its syllabus button
7. The footer links

## Making changes

1. Make a branch, or let GitHub make one when you edit a file on github.com and choose "Create a new branch."
2. Open a pull request. Netlify posts a preview link on it within a minute or two.
3. Click through the preview. When it looks right, press **Merge**. The live site updates shortly after.
