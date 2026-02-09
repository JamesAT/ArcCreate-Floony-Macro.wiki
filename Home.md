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
Split Methods | Result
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

### Create Elements

### Modify Elements

### Special Elements

### Selection

### The funny

### Changelog