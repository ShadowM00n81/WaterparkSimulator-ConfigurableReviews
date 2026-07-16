# ConfigurableReviews

Native BepInEx 6 IL2CPP plugin for Waterpark Simulator (CayPlay). Lets you switch off
individual causes of bad reviews via the config file.

## Nexus description

**Configurable Reviews** — Tired of one messy moment tanking your rating? This mod lets you
switch off individual causes of bad reviews, so you decide what guests will and won't
complain about.

**What it does:** The game gives guests many reasons to be unhappy — long queues, dirty
water, high prices, injuries, vomit on the floor, and more. Every one of those complaints
lowers guest mood (your park satisfaction / star rating) and shows up in the end-of-day
review cards. This mod exposes each complaint reason as an on/off switch in the config file.
Turn off the ones you don't want; leave the rest vanilla. There's also a single
`BlockAllNegativeThoughts` switch that suppresses every mood-lowering thought at once, and a
master switch to disable the whole mod. All switches default to off, so a fresh install
changes nothing until you edit the config. It's a general-purpose version of the idea behind
NoPushMod.

**Requirements:** BepInEx 6 (IL2CPP).

**Install:** Drop `ConfigurableReviews.dll` into
`...\Waterpark Simulator\BepInEx\plugins`, launch once, then edit
`BepInEx\config\com.shadowm00n81.configurablereviews.cfg`.

## How it works

Every guest complaint in this game is a **thought**: game code calls
`VisitorThoughtsSystem.AddThought(VisitorThoughtType)` whenever something happens to a guest.
Negative thoughts drag down guest mood (which feeds `GameManager` park satisfaction and the
star rating) and are counted into `EndOfDayReport.ThoughtCounts`, which `DailyReportUI.GetReviews`
turns into the end-of-day review cards.

The mod Harmony-prefixes the three registration entry points —
`AddThought(type)`, `AddThought(type, value)` and `AddThought_Rpc(thoughtType, thoughtValue)`
(the last one so co-op-synced thoughts are filtered too) — and returns `false` (skip
original) when the thought's reason is blocked in the config. A blocked thought never
exists: no mood hit, no satisfaction drop, no review card, no tablet "bad thoughts" entry.

`BlockAllNegativeThoughts` doesn't use a hardcoded list: it asks the game itself via
`VisitorThoughtsSystem.GetThoughtDefinition(type)` whether `ThoughtSO.MoodEffect < 0`, and
caches the answer per type. On any lookup failure it falls back to vanilla behaviour.

## Config (`com.shadowm00n81.configurablereviews.cfg`)

**[General]**
- `MasterEnable` (default `true`) — master switch for the whole mod.
- `BlockAllNegativeThoughts` (default `false`) — block every mood-lowering thought at once.
- `LogBlockedThoughts` (default `false`) — log each suppressed thought (testing aid; noisy).
- `LogAllThoughts` (default `false`) — diagnostic: log EVERY thought registration, blocked or
  not, to prove the hook fires. Very noisy — testing only.

**[BlockReasons]** — one `Block<Reason>` toggle per reason, all default `false` (vanilla):
Bored, Hungry, Thirsty, Tired, LowMoney, LowToilet, LowTrash, LowHygeine (game's own
spelling), SleptOnFloor, PoorService, TooExpensive, Confused, Waiting, WaitedTooLong,
BadDecorationLevel, Injured, Drowning, Disgust, Slipped, Panic, DislikedWatergun,
PhotographedByPervert, PoolWasDrained, WaterWasDirty, Burning, Freezing,
UsedDirtyAttraction, UsedWornAttraction, PickedUpByPlayer, GotBullied, LowExpectations,
Peeing, Vomit, SawVomit, Mischief.

The toggle-to-reason mapping uses the numeric `VisitorThoughtType` enum values from the
game's IL2CPP metadata (v0.4.31+), so a game update that renumbers the enum needs a re-check.

## Build

Run `build.ps1` (uses the Framework C# 5 `csc.exe` — no dotnet SDK needed; source must stay
C#-5 compatible). Output: `ConfigurableReviews.dll`.

## Field test checklist

**VERIFIED WORKING in field test 2026-07-16 (v1.0.1):** with `BlockWaiting` and
`BlockWaitedTooLong` enabled, a play session registered 4234 thoughts through the hook;
`Waiting` fired 2x and `WaitedTooLong` 2x, all four suppressed, every other thought type
(including unblocked negative ones like SawVomit/Slipped) passed through unchanged, zero
errors.

1. Launch with `LogBlockedThoughts = true` and e.g. `BlockWaitedTooLong = true`.
2. `BepInEx\LogOutput.log` should show three "Patched VisitorThoughtsSystem..." lines and
   "ConfigurableReviews v1.0.0 loaded (3/3 patches applied, 35 reason toggles available)."
3. Bottleneck a queue: with the block on, no "waited too long" moodlet appears above guests,
   the tablet's bad-thoughts panel stays free of it, the log shows
   "[ConfigurableReviews] Suppressed 'WaitedTooLong' thought.", and it is absent from the
   end-of-day review cards.
4. Toggle it back off and confirm the complaint returns (vanilla check).
