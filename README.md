# d2c-site-cro-plan

Writes a phone-first, page-by-page website change list with trust fixes, competitor comparisons, tracking and a priority order.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/d2c-site-cro-plan ~/.claude/skills/d2c-site-cro-plan
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the A/B test sizer.
- A phone, or a browser set to 390 px wide, to walk the site the way an ad visitor does.
- Store numbers for the last 30-90 days (sessions from ads, add-to-cart, checkouts, orders, COD cancels) if you have them.

## First run

```bash
cd ~/.claude/skills/d2c-site-cro-plan
python3 scripts/ab_sample_size.py --base 0.02 --lift 0.5 --daily-visitors 300
```

You should see "From 2.00% to 3.00% (+50%): 3,826 visitors per side, 7,652 in total" and "about 26 days" at 300 visitors a day. That tells you whether a site test can be read at your traffic. In Claude Code, say "write a CRO plan for [your store URL], checked on a phone".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
