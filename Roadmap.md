# 🗺️ Roadmap

> **Where The Forever Project is heading over the next few months.**
> Dates are targets, not promises — this is a free, fan-made project built in spare time with a lot of AI help.
> Everything ships as **Experimental** until it has been play-tested.

**Last updated:** 1 December 2026

---

## At a glance

| | Milestone | Target | Status |
|:-:|---|---|---|
| 🚀 | **Site live** — Horde 1–60 route, addons, About & Credits | **mid-December 2026** | ✅ Live (announcement to come) |
| 🧩 | **ForeverGuide** — the guide inside the game | **December 2026** | 🧪 Test build 0.2.0 released |
| 🧭 | **Alliance routes** | **started November 2026** | 🔨 In progress (1–20 drafted) |
| 🧪 | **Horde 1–20 play-tested** (stretch: 20–40) | **end of December 2026** | 🔨 In progress |
| ⚔️ | **Horde and Alliance 1–60 fully functional** | **end of February 2027** | 🔨 Horde 1–60 rebuilt, Alliance started |
| 💰 | **Gold, professions and other guides** included | **end of March 2027** | 🧪 Experimenting |
| ⚡ | **Site performance**, above all on phones | **December 2026** | 🔨 In progress |
| ♻️ | Updates, bug fixes and new experiments | **all the time** | 🔁 Ongoing |

---

## Timeline

```mermaid
gantt
    title The Forever Project — roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Launch
    Prepare public release           :done,   prep,    2026-11-15, 2026-11-23
    Site on its own address          :done,   live,    2026-11-23, 2026-11-26
    Final checks and announcement    :active, announce, 2026-11-26, 2026-12-15
    Site performance                 :active, perf,    2026-12-01, 2026-12-31
    Announced                        :milestone, m1,   2026-12-15, 0d

    section ForeverGuide addon
    Build 0.1.0                      :done,   fg1,     2026-11-29, 2026-12-01
    0.2.0 to level 60 released       :milestone, m4,   2026-12-01, 0d
    In-game testing and fixes        :active, fg2,     2026-12-01, 2026-12-31

    section Horde
    Rebuild as one route 1–60        :done,   hone,    2026-11-27, 2026-12-01
    Play-test 1–20                   :active, h120,    2026-12-01, 2026-12-31
    Play-test 20–40 (stretch)        :        h2040,   2026-12-20, 2026-12-31
    Horde 1–60 fully functional      :        h60,     2027-01-01, 2027-02-28

    section Alliance
    Draft 1–20                       :active, a1,      2026-11-27, 2026-12-31
    20–40 and 40–60                  :        a2,      2027-01-01, 2027-02-28
    Both factions ready              :milestone, m2,   2027-02-28, 0d

    section Extra guides
    Gold & professions experiments   :        g1,      2026-12-01, 2027-03-31
    Extra guides included            :milestone, m3,   2027-03-31, 0d
```

---

## The plan in detail

### 🚀 1. Go live — *live, announcement by mid-December 2026*

- [x] Horde 1–60 as **one route** from any starting zone, solo or with dungeons (it replaced the separate Balanced and Speedrun paces)
- [x] Real zone maps, quest details, class/role tips, dungeon toggle
- [x] Landing page, About & legal, Credits and Addons pages
- [x] Import your character from the game, start at your level, phone transfer
- [x] Quest colours, catch-up, and a switch to hide completed steps
- [x] **AdventureLog** and **ForeverGuide** addons on [Releases](https://github.com/liviu-stefan-pit/the-forever-project/releases) (progress sync, formerly GuideWebExport, is now part of AdventureLog)
- [x] Licence, privacy, AI-use disclosure, contribution rules and PR checks
- [x] Hosting on Cloudflare Pages at [theforeverproject.app](https://theforeverproject.app)
- [x] Automated check of the live pages on desktop and phone size; direct links to profile, transfer and quest pages fixed
- [ ] Faster guides on slow phones *(in progress)*
- [ ] Announce

### 🧩 2. ForeverGuide, the guide inside the game — *December 2026*

- [x] First test build (0.1.0): one step at a time, an arrow to follow, steps that tick themselves
- [x] 0.2.0: Horde route to 60, live kill and collect counters, class training, new ranks on the action bars, markers over people and monsters
- [ ] 0.2.0 features tested in the game
- [ ] Alliance guides

### 🧪 3. Play-test Horde — *by the end of December 2026*

- [x] Zephras Isle, levels 1–14 (one Shaman run, 27 November 2026)
- [ ] Durotar, Mulgore, Tirisfal Glades, Silverpine and the Barrens played through and fixed
- [ ] *Stretch goal:* **20–40** played through
- [ ] Tested routes lose the **Experimental** badge
- [ ] Recorded runs with **AdventureLog** feed the fixes

### 🧭 4. Alliance routes — *started November 2026*

Work happens on its own branch and is **not on the site yet**. The drafts pass the site build and the route checks, apart from one grind in Elwynn that is slightly too long. None of it has been played yet.

- [x] Alliance quest data and the tools to build and check the routes
- [x] Research for all four starting lines, which meet in Stormwind at about level 16
- [x] First draft of 1–20: Elwynn & Westfall, Dun Morogh & Loch Modan, Teldrassil & Darkshore, Zephras Isle, then a shared Redridge 16–20
- [ ] Review, merge and play-test 1–20
- [ ] 20–40 and 40–60
- [ ] Alliance side of the landing page switches from *Coming soon* to *Available*

### ⚔️ 5. Both factions complete — *by the end of February 2027*

- [x] Horde 1–60 rebuilt as one connected route
- [ ] Horde **and** Alliance 1–60 fully functional
- [ ] Dungeons, class tips and maps for every zone on both sides

### 💰 6. Gold, professions and more — *by the end of March 2027*

Experiments run in parallel from December; the good ones become part of the site.

- [x] First gold plan on the site: big purchases, saving pace, where to earn
- [x] Profession advice for your race and spec inside the guides
- [ ] Full gold-making guides
- [ ] Full profession levelling guides
- [ ] Other guides that prove useful along the way

### ♻️ Always

- Updates for new WoW Forever patches
- Bug fixes and route corrections from your reports
- New experimental features — try them, break them, tell us

---

## Help shape it

- Found a wrong quest, coordinate or step? Open a **[Route error](https://github.com/liviu-stefan-pit/the-forever-project/issues/new/choose)** report.
- Have an idea? Open a **feature request** on the same page.
- Want to contribute? Read **[CONTRIBUTING.md](https://github.com/liviu-stefan-pit/the-forever-project/blob/main/CONTRIBUTING.md)** first — every change goes through a reviewed pull request.

---

<sub>🤖 Vibe-coded for the win: built and maintained with lots of AI help and human review. See <a href="https://github.com/liviu-stefan-pit/the-forever-project/blob/main/AI_USAGE.md">AI_USAGE.md</a>.<br>
The Forever Project is a free, fan-made project, not affiliated with Blizzard Entertainment.</sub>
