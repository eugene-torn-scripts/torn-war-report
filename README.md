# Torn War Report

A [Torn City](https://www.torn.com) userscript that builds a **per-member ranked-war report** for your own faction. Pick a finished or a **running** war — and, if you like, an earlier end time — and see, for every member:

- **War hits** — successful ranked-war attacks
- **Outside hits** — successful non-war attacks made during the war window
- **Respect** gained
- **Assists / Failed** — own attacks that ended as an assist, or did not win
- **Attacked / Hit / Defended** — how many times the enemy attacked that member, how many of those landed, and how many they fought off
- **Turtle** — successful attacks on own faction members (turtling), and how many of those were hospitalizations
- **Anon** — hits on the member by a hidden (stealthed) attacker outside the war

All times are **Torn City Time (TCT = UTC)**, the same as in Torn.

Works on desktop browsers (Tampermonkey / Violentmonkey) and inside **Torn PDA**.

---

## What it does

1. Lists your faction's ranked wars (`/faction/rankedwars`), finished and running.
2. For a finished war with the full window, pulls the official war report (`/faction/{id}/rankedwarreport`) for scores and the enemy summary.
3. Reads the faction attack log from the war start to the chosen end time (`/faction/attacks`), paged 100 at a time, and folds it into a per-member table.
4. Splits every attack into **war vs outside** (via the `is_ranked_war` flag) and **outgoing vs incoming**, so you get both what each member dealt out and what they took.

The numbers are cross-checked against Torn's official report: per-member war-hit counts and respect match the report exactly.

---

## Columns (your faction)

| Column | Meaning |
|---|---|
| **War hits** | Successful attacks that counted for the war |
| **Outside hits** | Successful attacks during the war that did **not** count for the war |
| **Total hits** | War + outside |
| **Respect** | Respect gained from successful attacks |
| **Assists** | Own attacks with the result `Assist` (another attacker made the final hit) |
| **Failed** | Own attacks that did not win: `Lost`, `Stalemate`, `Escape`, `Timeout`, `Interrupted` |
| **Attacked** | Times the enemy attacked this member (ranked-war attacks; stealthed ones included) |
| **Hit** | Times the enemy's attack landed (member was beaten) |
| **Defended** | Times the member fought the attacker off |
| **Turtle** | Successful attacks on **own faction** members during the war (turtling), with the hospitalization count. These attacks are not counted in Outside hits or Attacked / Hit / Defended |
| **Anon** | Successful non-war hits on this member by a stealthed attacker (Torn shows "Someone"). Your own members' stealthed attacks show their name in the faction log, so these are players outside your faction |

**Columns** (the chips above the table) turn each column on or off. The choice is saved in this browser and also applies to the CSV export.

**Stealthed hits.** The faction log always names your own members, also on stealthed attacks, so stealthed turtle hits count in Turtle. A stealthed enemy war hit hides the attacker: Attacked / Hit count it for your member, and the enemy section shows it in one "Stealthed attackers" row (running war or an earlier Until time).

Click any column header to sort. A totals row sums the whole faction.

**Export CSV** (above the table) saves the table in the current sort order. In Torn PDA the button is **Copy table** and copies the table to the clipboard as tab-separated text (paste into a spreadsheet).

**Until (TCT)** (next to the war picker) sets the end time of the report in Torn City Time: any time between the war start and the war end, or now for a running war. The default is the war end (or now). Only attacks up to this time count.

**Running wars and earlier end times.** A running war has no official report yet, and the official report always covers the whole war. So for a running war, or for a finished war with an earlier **Until** time:

- the scores are the live scores from the war list (running war, end time = now), or the sum of war-hit respect from the attack log up to the end time;
- the enemy section is built from your attack log: each enemy member's successful war hits on your members and the respect for them;
- members who did not attack yet still show (from the faction member lists).

**Turtle: include N min before war** (next to Generate) widens the window for the Turtle column only. Factions often start to turtle just before the war, so the enemy can't hit them in the first minutes. Set N, then generate the report again. Pre-war attacks count only for Turtle and show as `pre-war` in the attack list.

Click any non-zero number to open the list of attacks behind it (time in TCT, attacker, defender, result, war/outside/stealth, respect, and a link to the Torn attack log). Click the number again to close the list.

---

## Requirements

- **API key level:** a **Limited Access** key (or higher).
- **Faction permission:** your faction position must have **API access** enabled. Without it Torn refuses the attack log with *error 7* — a public/minimal key is **not** enough. Ask your faction leader to enable API access for your position, or use a key from a member who has it.

Get a key at **Settings → API** on torn.com. The key is stored only in your browser and is sent only to `api.torn.com`.

---

## Install

1. Install a userscript manager (Tampermonkey / Violentmonkey).
2. Open [`torn-war-report.user.js`](./torn-war-report.user.js) and paste its contents into a new script.
3. Open any `torn.com` page, click the icon in the footer, paste your API key, pick a war, and hit **Generate report**.

---

## Limitations

- **Your faction only.** Torn only exposes your own faction's attack log. For the **enemy** you get a totals-only summary (attacks + score per member) from the official report — their per-attack detail isn't readable via the API.
- **About the last year only.** Torn keeps roughly the last **365 days** of the faction attack log. Wars older than that return an empty log and can't be rebuilt into a report, so the picker only lists wars recent enough to fetch. The official score summary still exists for older wars, but the per-member hit/hit-back detail is gone.
- **A full war is slow.** The attack log is read in pages of 100, paced to stay under Torn's 100-requests-per-minute ceiling. A busy war is a few thousand attacks (~30 pages, roughly 20–40 seconds). If Torn rate-limits (error 5) the fetch pauses 60 seconds with a visible countdown and resumes exactly where it stopped. Keep the panel open until it finishes.
- **War vs outside** relies on Torn's `is_ranked_war` flag.
- **Respect estimate.** Torn sometimes logs a won war hit with 0 respect, but the official report counts respect for it. The script then estimates the respect from other hits on the same defender (base respect × the hit's modifiers) and shows the value with `≈`. In the real-data check, this estimate matched the official report to 0.01 respect.
- **Checked on real data.** 15 finished wars of one faction (Jan–Dec 2026): per-member war hits and respect match the official report in all 15 wars. Enemy war hits and score rebuilt from the attack log match the official report in all 15 wars (score ±1 from rounding).

---

## Privacy

- No backend, no telemetry. The script talks only to `api.torn.com`.
- Your API key lives in this browser's `localStorage` and nowhere else. Remove it any time from **Settings → Remove key**.

---

## Like the script?

Send a Xanax to [eugene_s [4192025]](https://www.torn.com/profiles.php?XID=4192025).
