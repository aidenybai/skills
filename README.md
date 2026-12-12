# Skills

[![skills.sh](https://skills.sh/b/aidenybai/skills)](https://skills.sh/aidenybai/skills)

The agent skills I use every day to build and review user interfaces.

Agents write UI that looks right in one screenshot with demo data. Then it shifts when the font loads, flashes the wrong state while it fetches, overflows at 320px, and shows "Failed" for a run that stopped on purpose.

These skills hold agents to the bar I hold myself to. Every rule came from a real bug in a shipped pull request or a review session at [Million](https://million.dev).

## Install

```bash
npx skills@latest add aidenybai/skills
```

Or, in Claude Code, install it as a plugin:

```
/plugin marketplace add aidenybai/skills
/plugin install aiden@aidenybai
```

Plugin skills are namespaced, so you call them as `/aiden:review-ui`. Claude still picks them up on its own when your request matches.

## Why use it?

Agents stop at "looks fine".

Ask an agent to review a page and it reads the code, checks that the component renders, and approves it. It doesn't hold the JavaScript to see the paint before hydration. It doesn't measure that the skeleton is 4px shorter than the table it stands in for. It doesn't notice that `useMediaQuery` picks the desktop layout on the server, so every phone sees a jump.

None of these show up in a screenshot. All of them show up for users.

These skills list the specific mistakes, how to measure them, and how to fix them. "Looks fine" is not done. "Measured flush" is.

## Reference

- **[review-ui](skills/review-ui/SKILL.md)**: Review a page, component, or UI diff against a strict rubric. Nothing moves, nothing flashes, everything is fast, every state is true, and every width works. It covers layout shift, skeletons, speed, polling, errors and empty states, state correctness, worst-case data, touch, accessibility, keyboard, consistency, copy, and security, and it measures what it can instead of eyeballing it.

## License

[MIT](LICENSE)
