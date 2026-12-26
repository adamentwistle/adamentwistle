i'm adam, an applied ai engineer. i build the scaffolding around coding agents (memory, discipline, orchestration) for the way my own brain works, so the work survives my attention span. the patterns and the dead-ends go on [x](https://x.com/aae_on_x).

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/map-narrow-dark.webp" />
  <source media="(max-width: 600px)" srcset="assets/map-narrow-light.webp" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/map-dark.webp" />
  <img src="assets/map-light.webp" width="100%" alt="where agent work falls over, and what i built for it. you walk away mid-project: legwork /wrap. starting again is the hard part: legwork /pickup. agents skip the boring discipline: fable-skills. you want agents to take projects, not tasks: orchi." />
</picture>

### the one i'd start with

<a href="https://github.com/adamentwistle/legwork">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/legwork-narrow-dark.webp" />
  <source media="(max-width: 600px)" srcset="assets/legwork-narrow-light.webp" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/legwork-dark.webp" />
  <img src="assets/legwork-light.webp" width="100%" alt="legwork: project memory for claude code that survives you walking away. on tuesday /wrap logs the session and writes the next prompt; on friday /pickup briefs you back in and offers to run it." />
</picture>
</a>

two lines inside claude code:

```
/plugin marketplace add adamentwistle/legwork
/plugin install legwork@legwork
```

### the new ones

<a href="https://github.com/adamentwistle/thumbless">
  <img src="assets/thumbless.svg" width="100%" alt="thumbless: your phone, hands free. say it once. it taps, types and scrolls, and asks before it sends." />
</a>

picking up my phone is the easiest way to lose my focus, so i built [**thumbless**](https://github.com/adamentwistle/thumbless). you say what you want done, it opens the app and does the tapping, then checks with you before it sends anything. works in the android apps you already have, and from your computer over mcp.

free to use, bring your own key (claude, gpt, gemini, grok). [grab the apk](https://github.com/adamentwistle/thumbless/releases/latest).

<a href="https://github.com/adamentwistle/fingerless">
  <img src="assets/fingerless.svg" width="100%" alt="fingerless: your computer, hands free. ask once. it uses your apps, and asks before it sends." />
</a>

[**fingerless**](https://github.com/adamentwistle/fingerless) is the desktop half. type or say what you want done and it uses the apps on your computer, then checks with you before it sends anything. pair it with thumbless and either one can use the other. it's early, and it needs linux with hyprland.

### the rest

- [**fable-skills**](https://github.com/adamentwistle/fable-skills): 39 engineering-discipline skills. on a blind-graded benchmark of single-turn answers across nine task areas, opus 5 went from 90% to 95% with the two or three relevant skills loaded. fable 5.1 bare scored 94%.
- [**orchi**](https://github.com/adamentwistle/orchi-build): for when you want agents to take on projects, not tasks. it plans the work, hands it out to claude code agents in herdr and only asks you when a decision needs a human. needs a mac.
- [**herdr-territory**](https://github.com/adamentwistle/herdr-territory) and [**claude-code-mods**](https://github.com/adamentwistle/claude-code-mods): see what your agents are doing, as a live map or a pixel-art office.
- [**agent-eng-kit**](https://github.com/adamentwistle/agent-eng-kit): stdlib tools for agent engineering. injection gauntlet, mcp replay proxy, session profiler.
