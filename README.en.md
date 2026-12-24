# 啧 · Ze

[简体中文](README.md) · [Install](#install) · [Try it](#try-it) · [Triggers](#triggers) · [MIT](LICENSE)

![One click of the tongue becomes two. 啧… → 啧啧!](docs/ze.svg)

**One click of the tongue can mean “not quite.” Two can mean “now that’s good.”**

In Chinese, you can write that sound as **啧** (*zé*). The second click is the one we’re after.

Ze is an Agent Skill for the moment you can tell a draft is off but can’t say why. Give it the draft and a reaction. It finds what’s getting in the way, keeps what works, and checks the revision. If you only want a better prompt for the next person or tool, it stops there.

## Try it

After installation, paste this into a fresh Codex chat. “Hmm…” works here just like “啧”. To select the skill explicitly, start with `$ze` instead.

```text
Hmm… this reads like a mass email.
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
| Hmm, keep the face from B. Try three cuts for the shorts. | Hold the reference steady. Compare a fitted diagonal hem, gathered silk and armor over one hip. |
| Meh. All five look alike. | Find an assumption every version shares, like “the map belongs in her hands,” and design around a different one. |
| Tsk, just give me the prompt. Don't generate anything. | Describe the composition, movement, constraints and checks in a usable brief. Stop there. |

## The first time it looks finished, start testing

> Ugh, one wrong date and I have to fill in the whole spreadsheet again. Fix that.

Suppose the import must succeed or fail as a batch. Reproduce the failure with an invalid date on row 37, make the fix, then run the same file again.

- Does the error take you to row 37 with your other entries intact?
- Did the failed attempt leave partial data in the database?
- When you correct the date and retry, does each record appear exactly once?

The checks depend on the work. Play the animation at speed, then step through it to catch a sliding foot. Recalculate the denominator in a report and see whether a reasonable change in assumptions reverses the recommendation.

For substantial work, Ze looks at real references, gets a rough version working end to end, then spends most of the effort comparing and revising. If small fixes stall, it tries another approach. When available and permitted, a fresh agent reviews the result independently. Ze checks the final artifact and tells you what changed, what it verified and what remains uncertain.

## Install

Clone the repository, or open the root folder of a downloaded copy.

```sh
git clone https://github.com/sgflamel/ze-skill.git
cd ze-skill
```

Run the block for your system. It copies only [skills/ze](skills/ze/) and leaves an existing installation alone.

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

## Triggers

**Start with the sound you’d actually make.** Ze looks for an opening reaction and a reason to revise. You can type both in your own language.

| Language | Openers | Try it |
| --- | --- | --- |
| English | tsk, tut, meh, ugh, hm, hmm | Hmm… the opening still sounds like an ad. |
| 中文 | 啧、嘖 | 啧，标题再短一点，别动正文。 |
| 日本語 | うーん、う〜ん、う～ん、んー、チッ、ちっ、チェッ、ちぇっ | うーん、もう少し自然な言い方にできる？ |
| 한국어 | 음, 흠, 쯧, 쯧쯧 | 음… 아직 좀 딱딱해요. 더 부드럽게 고쳐 주세요. |
| Français | bof | Bof… raccourcis la fin. |
| Español | uf, puf | Uf, suena muy formal. Hazlo más cercano. |
| Deutsch | hm, hmm | Hm, der Einstieg ist zu lang. Kürz ihn bitte. |
| Português | hum | Hum… deixa o título mais curto. |

When you’re reviewing a draft, **“Hmm… still too stiff” suggests another pass. “Hmm, what did you change?” asks for an explanation.** “啧啧，就这个” means you’re happy with it. “啧啧, still too long. Cut it in half” asks for an edit.

Leading whitespace, capitalization, repeated sounds and ellipses are fine. The opening has to be an interjection in context. “Mehdi, fix this” starts with a name. Without a matching opener, ordinary requests still go through as usual.

**The opener doesn’t set the output language.** Try `Hmm, make this French email warmer.` By default, any explanation will be in English and the email will stay in French. The host model decides when to select Ze. You can always call it directly with `$ze` and ask in any language.

## Still not quite?

Bring a before-and-after pair. Remove private details, include your exact request, and point to one thing you wanted to keep and the detail that made you click your tongue again.

[Skill instructions](skills/ze/SKILL.md) · [Examples](skills/ze/references/examples.md) · [Quality checks](skills/ze/references/checks.md) · [Evaluation cases](evals/README.md)
