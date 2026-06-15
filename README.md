# lp-visit-brief

A Claude Code / Claude Desktop **skill** that generates a polished one-page PDF visit brief for hosting an LP, prospective LP, family office, co-investor, or other guest on a multi-stop company/portfolio tour.

Produces a FutureX-styled brief with a schedule table, an "About the day" section (profiling the host fund and each stop), and a links section — in English or Chinese.

## What's in here

```
SKILL.md                     # the skill definition (instructions + trigger)
assets/brief_template.html   # the HTML template rendered to PDF
assets/zpilot_example.md     # a worked example
```

## How to install

Copy the whole `lp-visit-brief/` folder into your personal skills directory:

```bash
# clone, then copy into your Claude skills folder
git clone https://github.com/codybububot/lp-visit-brief.git
cp -R lp-visit-brief ~/.claude/skills/lp-visit-brief
```

(Don't nest the README/git folder — what matters is that `~/.claude/skills/lp-visit-brief/SKILL.md` exists.)

Restart Claude Code, and the skill becomes available.

## How to use

Just ask, e.g.:

- "make a visit brief for [name]'s visit on [date]"
- "turn this agenda into an LP brief"
- paste an existing itinerary and say "reformat this into a visit brief"

Give it the guest name, the date, and the stops/agenda. Output is a one-page A4 PDF.
