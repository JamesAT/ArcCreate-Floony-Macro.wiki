Here you can find the manual, instruction, and something something (pls give me motivation to do this)

# Macro Structure
## Arcs Segmentation
This macro select and splits/generate arcs into segmented patterns.
Use **Generate** macros by picking two arcs (dominant + target).
Use **Split** macros by selecting one or more arcs.

GLOBAL SETTINGS:
- **Force Lines:** Forces segmented arcs to use height lines even in same y position.
- **Type (Stasis/Rice):** 1 = Disabled | 2 = [Stasis (no trace)](https://youtu.be/Vi5DSSI2RD0?si=bubfyBOVN10PJEh_&t=80) | 3 = Stasis + Trace
- **Multiplier (Rice):** Shortens segments when using Rice split (Default = 0.5).

**Generate Macros (Run any macro in Generate > then pick two arcs):**
Pattern Type | Description
-- | --
Zig-Zag (brr) | Alternates segments between the paths of Arc A and Arc B, creating a jagged movement.
[Ran / Reverse Ran](https://youtu.be/YIqXigtzfDc?si=cq7wO9NKO5kIVbdf&t=132) | Focuses the segments toward the end position (Ran) or start position (Reverse) of Arc B.
[Square Wave](https://youtu.be/VzZlJeC_CGs?si=xrbxEdVW86u06R1M) | Creates "blocky" movements that jump instantly between the two arcs.
Line | Connects the two arcs with short, straight horizontal segments at every beat interval.

Generate Usage Steps:
1. Run a Generate macro (e.g., Zig-Zag).
2. When prompted, select **Dominant arc** (arc A) and **Target arc** (arc B).
3. The generator will split the arc duration into beatline-based slices and create segments according to the chosen type.<br>
Note: arcs A and B must share: start timing, end timing, color, timing group, and void status.

<br>

**Split Macros (Run any macro in Split > then pick a single arc or multiple in chronological order):**
Split Methods | Description
-- | --
Normal | Splits the arc into equal segments based on the current beatline density.
Chunky | Creates a "stepped" look by adding midpoints to every slice.
Rice | Converts the arc into many tiny segments. Use the Multiplier and/or Type to adjust their length,<br>and whether to add traces or not
[Staircase](https://youtu.be/-XWujI-LWJg?si=uX2LODOO-iIhNISA&t=50) | Creates vertical jumps between segments for a stair-like arc pattern.
[Amygdata](https://youtu.be/ZyR2I5v_SIw?si=FE8071wlQx4Jk-cE&t=24) | Generates vertical "height lines" for every segment slice.
Point (0ms) | Replaces the arc with a series of instant, 0ms long points.

Split Usage Steps:
1. Select one or more arcs in the editor.
2. Run the desired Split macro under Segmentation → Split.
3. The macro will replace the selected arcs with the segmented output.

<br>

IMPORTANT BEHAVIOR & DETAILS:
- **Selection & validation:** Generate macros requires two arcs selected through prompts; the script checks that both arcs have identical start/end timings, same color, same timing group, and same voidness. If they overlap identically (same start/end XY and type), it refuses.
- **Slices Density:** Slices are determined by your Beatline Density. If you want more segments, increase the density in the editor.

TIPS:
- Use Zig-Zag (brr) for fast alternating motion between two arcs.
- Use Chunky for blocky, stepped motion.
- Use Rice + small Multiplier for dense point-like segmentation.
- If segments overlap badly with following notes, adjust beatlineDensity or reduce Multiplier.

## Effect / Gimmick
### Arc Rain
### Timing Tools
A Collection of timing-effect macros to produce gradual / stutter or glitch / easing gimmicks:
- **Gradual** = smooth BPM interpolation using easing functions.
- **Bounce** = BPM that eases from initial → mid → initial (bouncy curve).
- **Glitch** = segmented high/negative BPM stutters for glitch effects.1. 

GLOBAL SETTINGS / DEFAULTS:
- **Division**: number of segments per selected time range (defaults to Context.beatlineDensity or last used).
- **Start / End BPM**: expressions are allowed (evaluated via evaluateMathExpression).
- **Easing**: many presets supported (linear, quad in/out, cubic, quart, quint, expo, elastic, etc.).
- **Glitch segments**: default: Context.beatlineDensity × 4; glitch BPM defaults to current BPM; rangeBPM default is large.

**MACROS TYPES:**
Macro | Function | Key Details
-- | -- | --
GRADUAL | Creates a smooth tempo transition. | Interpolates BPM between Start and End values using chosen easing. Distributes timing points evenly.
BOUNCE | Creates a tempo "swell." | Splits the range in half: eases from Initial → Mid, then returns from Mid → Initial. Ends at the original bpm.
GLITCH | Creates rapid BPM flickering. | Alternates BPM aggressively between ±Range and Glitch values every 1ms. Best used for short, high-intensity ranges.

**DIALOG FIELDS (Gradual / Bounce):**
Field | Description | Supported Values
-- | -- | --
Division / Segments | Determines the number of intermediate timing points created. | Integers (e.g., 8, 16, 32)
Start / End BPM | The target tempo values for the transition. | Numbers or Math Expressions
Easing | The mathematical curve used for the BPM transition. | Presets: l, qi, qo, qio, ci, qrnti, elio, etc.

USAGE STEPS:
1. Select a time range (tStart, tEnd).
2. Run the desired timing macro (Gradual / Bounce / Glitch).
3. Fill dialog values (division, BPM expressions, easing) and confirm.
4. Inspect and, if needed, adjust timings manually.

IMPORTANT BEHAVIOR & DETAILS:
- **Expression support:** BPM fields accept arithmetic expressions (e.g. 120 / 2) evaluated by evaluateMathExpression = useful for dynamic BPMs.
- **Easing functions:** Many easing curves are available; choose ones like **exi/exo** for exponential ramps or **elio/elo** for elastic feel.
- **Glitch caution:** Glitch creates extreme BPMs (often negative or extremely large). Use only in short bursts and test audio/visual feedback.
- **Division edge-cases:** Very high divisions can create many timing events; keep performance in mind.

TIPS:
- For musical-feeling accelerando, use Gradual with division ≈ beatlineDensity and a smooth easing (l or qio).
- Use Glitch only on short ranges; check often = high absolute BPMs can behave unexpectedly.

### Pause / Sudden / Teleport
A Collection of timing-effect gimmicks that manipulate timing points relative to long notes:

## Create Elements
This macro adds something

## Modify Elements
This macro modify something

## Special Elements
This macro is a special one

### Camera

## Selection
This macro selects something

## The funny
This macro is kinda funny

## Changelog
This shows the full history of what changed so far