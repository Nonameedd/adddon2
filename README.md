# Closest ESP 2.0

Meteor Client addon for **Minecraft Java 26.3**. It searches blocks in already-loaded chunks, groups adjacent blocks into veins, and renders the nearest selected veins.

## Features

- Select multiple block types at the same time.
- Show a configurable number of closest **veins per block type** (default: 1 each).
- Set a global maximum number of displayed veins.
- Group same-type blocks touching by face, edge, or corner. Increase `vein-link-distance` to merge blocks with a small gap.
- Show every block in each vein, or only its nearest representative block.
- Highlight large veins with separate outline and fill colors.
- Minimum and maximum search distance.
- Configurable scan interval.
- Tracer mode: nearest vein only or every displayed vein.
- Labels with block name, ore count in the vein, distance, and optional coordinates.
- Optional sound alert for newly found veins inside a configurable distance, with cooldown.
- Render safety cap for the number of individual ore boxes.

## Vein grouping logic

Each selected block type is grouped independently. A breadth-first search forms connected components: with the default link distance of `1`, blocks touching by a face, edge, or corner are one vein. The closest block in each component is used as the tracer/label anchor, while the component size is shown in the label. This means `veins-per-block-type = 1` means one nearest *vein* of each selected type, not one individual ore block.

`vein-link-distance = 2` or `3` deliberately merges blocks with a larger gap. This can combine nearby but naturally separate deposits, so `1` is the recommended default.

## Install the addon

1. Make sure the game is **Minecraft Java 26.3**, with Fabric Loader and the matching Meteor Client build installed.
2. Download or extract this project ZIP on your computer.
3. Create an empty repository on GitHub.
4. Open the extracted `closest-esp` folder and upload **the contents of that folder** to the repository root. Make sure the `.github/workflows/build.yml` file is included. Commit the files.
5. Open the repository's **Actions** tab. The `Build Closest ESP` workflow will compile the addon.
6. Open the successful workflow run and download the `closest-esp-jar` artifact.
7. Extract the downloaded artifact and put the `closest-esp-2.0.0.jar` file into the Minecraft `mods` folder alongside Meteor Client.
8. Launch Minecraft. In Meteor's Render category, enable `closest-block-esp` and configure its settings.

If the Actions run fails, open the failed run, expand the failed step, and share the complete error log. The JAR has not been compiled locally in the environment where this project was prepared, so the first GitHub build is the compile verification step.

## Recommended starting settings

- `blocks`: add the block types you want to find.
- `minimum-range`: `0`.
- `maximum-range`: `128`.
- `veins-per-block-type`: `1`.
- `maximum-total-veins`: `50`.
- `vein-link-distance`: `1`.
- `render-all-vein-blocks`: enabled.
- `tracer-mode`: `Nearest` (switch to `All` to draw a line to each target vein).
- `labels`: enabled.
- `alert-new-veins`: enable only if you want sound alerts.

## Search limitations

The addon only searches chunks already loaded by the Minecraft client. It does not force-load chunks, query the server for hidden/unloaded blocks, or bypass server-side protections. Scan cost depends on the loaded area and selected block types; increase `scan-interval` or reduce `maximum-range` if you notice performance impact.
