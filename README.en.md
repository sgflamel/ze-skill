# 啧 · Ze

[简体中文](README.md) · [Install](#install) · [Try it](#try-it) · [Languages](#languages)

![One click of the tongue becomes two. 啧… → 啧啧!](docs/ze.svg)

**One click of the tongue can mean “not quite.” Two can mean “now that’s good.”**

In Chinese, you can write that sound as **啧** (*zé*). The second click is the one we’re after.

Ze is an Agent Skill for the moment you can tell a draft is off but can’t say why. Give it the draft and a reaction. It finds what’s getting in the way, keeps what works, and checks the revision. If you only want a better prompt for the next person or tool, it stops there.

## Try it

After installation, paste this into a fresh Codex chat. No Chinese keyboard needed.

```text
$ze This sounds like a mass email.
Give me just the revised body.

Draft
Dear Professor, we are writing to
request your feedback following a
change in the arrangements.

Context
Professor Zhou lent us three maps
last week. The show now runs through
Friday. Can we return the maps a few
days later than planned?
```

**One possible revision**

> Professor Zhou, the exhibition now runs through Friday. Could we return the three maps you lent us last week a few days later than planned?

Watch what happens to **Friday**. It’s the last day of the show. Write “We’ll return them on Friday” and a polite request has quietly become a decision made on someone else’s behalf.

## Five options. Why do they all look the same?

Ze grew out of a character design review for a game. We were designing a historian who fought with a red brush and a campaign map. Five variations later, the sleeves, headpiece and pose had changed. In every sketch she was still holding up a map.

**What if she wore the map?**

> A brass spindle sits across her lower back. The map unwinds around her legs to form a skirt, the free end resting in her left hand. She traces a route along the hem with her brush. The red line runs off the silk and onto the ground.

One decision gave her a silhouette, a gesture and a way to cast a spell.

How much Ze changes depends on what you liked.

| Your feedback | What Ze does |
| --- | --- |
| `$ze` Keep the face from B. Try three cuts for the shorts. | Hold the reference steady. Compare a fitted diagonal hem, gathered silk and armor over one hip. |
| `$ze` All five look alike. | Find an assumption every version shares, like “the map belongs in her hands,” and design around a different one. |
| `$ze` Just give me the prompt. Don't generate anything. | Describe the composition, movement, constraints and checks in a usable brief. Stop there. |

## The first time it looks finished, start testing

> $ze I got one date wrong. Why do I have to fill in the whole spreadsheet again?

Suppose the import must succeed or fail as a batch. Reproduce the failure with an invalid date on row 37, make the fix, then run the same file again.

- Does the error take you to row 37 with your other entries intact?
- Did the failed attempt leave partial data in the database?
- When you correct the date and retry, does each record appear exactly once?

The checks depend on the work. Play the animation at speed, then step through it to catch a sliding foot. Recalculate the denominator in a report and see whether a reasonable change in assumptions reverses the recommendation.

For substantial work, Ze looks at real references, gets a rough version working end to end, then spends most of the effort comparing and revising. If small fixes stall, it tries another approach. When available and permitted, a fresh agent reviews the result independently. Ze checks the final artifact and tells you what changed, what it verified and what remains uncertain.

## Install

Download or clone this repository. From the repository root, run the block for your system. It copies only [skills/ze](skills/ze/) and leaves an existing installation alone.

**macOS / Linux**

```sh
root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$root"
if [ -e "$root/ze" ] || [ -L "$root/ze" ]; then
  echo "ze already exists. Compare versions before updating."
else
  cp -R skills/ze "$root/ze"
fi
```

<details>
<summary>Windows PowerShell</summary>

```powershell
$base = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$root = Join-Path $base "skills"
New-Item -ItemType Directory -Force -Path $root | Out-Null
$dest = Join-Path $root "ze"
if (Test-Path -LiteralPath $dest) {
    Write-Output "ze already exists. Compare versions before updating."
} else {
    Copy-Item -LiteralPath "skills/ze" -Destination $dest -Recurse
}
```

</details>

[Try the example](#try-it) in a new Codex chat. To call Ze directly, type `$ze` followed by your request. For other hosts that load `SKILL.md`, follow their installation conventions. Ze needs no separate service or key. Research, rendering, hands-on testing and independent review depend on the tools and permissions available in your session.

## Languages

**Type `$ze` and ask in your language.** For implicit selection, start your own message with the simplified Chinese character `啧` after any leading whitespace, then ask for or clearly imply a revision in any language.

| Input | Expected behavior |
| --- | --- |
| 啧, the opening still feels stiff. | Revise the draft under discussion. |
| `$ze` Make this email warmer. Keep it in French. | Return a warmer French email. |
| `$ze` この見出しを短くして。 | Shorten the Japanese headline. |
| 啧啧，就这个。 (“That’s the one.”) | Leave it alone. |
| 啧啧, still too long. Cut it in half. | Keep editing. The request decides. |
| 啧, how do you pronounce this character? | Answer the question normally. |

By default Ze explains in the language of your request and edits in the language of the source. You can specify either separately. The host model decides whether to select the skill automatically. Everyday reactions like “tsk” and “ugh” have no special meaning here.

## Still not quite?

Bring a before-and-after pair. Remove private details, include your exact request, and point to one thing you wanted to keep and the detail that made you click your tongue again.

[Skill instructions](skills/ze/SKILL.md) · [Examples](skills/ze/references/examples.md) · [Quality checks](skills/ze/references/checks.md) · [Evaluation cases](evals/README.md)
