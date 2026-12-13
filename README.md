# motion-skills

> **This repo has moved to [novas-mv/skills](https://github.com/novas-mv/skills).**
> Both plugins below are there now, with our other Claude Code plugins. New updates go there only.
> To switch:
>
> ```bash
> claude plugin marketplace add novas-mv/skills
> ```
>
> ```bash
> claude plugin install micro-motion@novas
> ```
>
> ```bash
> claude plugin install animated-site-modules@novas
> ```
>
> Your old install from this repo keeps working, but it gets no more updates.

Claude Code skills for web and UI motion.

| Plugin | What it does |
|---|---|
| [`micro-motion`](plugins/micro-motion) | One set of easing, duration and spring tokens, with the same curves in CSS, Motion (Framer Motion) and GSAP. It has 10 recipes for product UI micro-interactions: button press, toggle, menu, modal, sheet, toast, list add/remove, tab indicator, accordion, copy/success. Each recipe has interruption and reduced-motion rules. A check page shows them all, with slow-motion and reduced-motion switches. |
| [`animated-site-modules`](plugins/animated-site-modules) | 30 animated website effects (scroll, hover, click, ambient) as a reference library. Each has when-to-use rules, how it works, settings, re-theme variables, and phone and accessibility notes. The effects come from the MIT-licensed [cinematic-site-components](https://github.com/robonuggets/cinematic-site-components) library. |

Use `micro-motion` for app UI: controls, overlays, state changes. Use `animated-site-modules` for marketing pages: heroes, scroll sections, showpiece effects.

## Install

```bash
claude plugin marketplace add novas-mv/motion-skills
```

```bash
claude plugin install micro-motion@motion-skills
```

```bash
claude plugin install animated-site-modules@motion-skills
```

Restart running Claude Code sessions to pick the skills up. To get updates:

```bash
claude plugin marketplace update motion-skills
```

## Licence

MIT. See [LICENSE](LICENSE). `animated-site-modules` credits its source in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
