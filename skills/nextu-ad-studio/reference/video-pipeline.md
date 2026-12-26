# Next U video pipeline (S7 → S12 → S14/S16/S18)

For **video** projects. One true generation step (the script), one optional scene-photo step, then deterministic derivations. Only the script uses your model; everything downstream is parsed from it server-side, so it matches the website exactly.

> **Scope:** this file covers the **authoring half only** — the prompts and the storyboard. It is
> free and no media exists at the end of it. Rendering the actual frames, scene videos, music and
> the final master is the **production half**, and the CLI does all of it (`nextu plan` →
> `generate-image` / `generate-video` / `generate-music` → `compose`). See **SKILL.md §6**.
> Don't finish this file and send the user to the website — they don't have to leave the terminal.

## 0. Prerequisites

- Project `output` = `video` (`nextu create … --output video` or `nextu set-inputs <id> --output video`).
- A product name (set / extracted).
- Recommended before the script — set the shoot settings so the script is written for them:

```bash
nextu set-settings "$id" --video-model grok --direction imagePromo --video-ar 9:16 --video-res 720p --duration 15
# unboxing style with a person on camera:
#   nextu set-settings <id> --direction unboxing --unboxing-person
```

Use `nextu options` to see the legal `--video-model` / `--direction` / aspect-ratio / resolution values, and the marketing-concept list for the product's category.

## Reference images

Choose an enabled model from `videoModels`. Check `videoModelOptions` for the
allowed resolutions and credits per second. If the requested model is missing,
stop and ask before switching. Do not start a paid job on a fallback model.

| Model | ID | Resolution | Example reference |
| --- | --- | --- | --- |
| HappyWan | `happywan` | 720p or 1080p | `Image1` for the product, `Image2` for the setting |
| Muse Video 2.0 | `muse2` | 720p only | `@Image1` for the product, `@Image2` for the setting |

Use 1–9 images per scene. Number them in the actual order sent for that scene.
On a model change, prepare and save a new `s7_script` using its current contract.
In Step 5, keep `Scene N:`, `References:` and `Video Prompt:` for each scene.
Derive `s16_video_prompts` again. Check each reference against the selected
product, person, outfit or environment images (S9/S11/S112/S13). Skip S14/S15.
Neither model chains the previous scene’s final frame. Recheck the plan after
derivation, resolve warnings and confirm the budget before generating media.

Run `nextu options --json`, then choose one setting, for example
`nextu set-settings "$id" --video-model happywan --video-res 1080p` or
`nextu set-settings "$id" --video-model muse2 --video-res 720p`.

## 1. Script — `s7_script` (generate)

The only LLM step. `prepare` returns the prompt + a save-contract; generate the script with your own model per that contract, then save.

```bash
nextu prepare <id> s7_script            # optionally --concept "…" and/or --language en
#   → generate the JSON envelope your model produces, following the contract, then:
nextu save <id> s7_script --file script.json     # or --stdin, or inline
```

The saved script is a JSON envelope whose `rawMarkdown` lays out the shoot as **Step 4** (per-scene starting frames), **Step 5** (per-scene motion / video prompts), **Step 6** (audio & music), and **Step 7** (logo). The exact envelope shape is defined by the `prepare` contract — follow it; do not hand-author the structure from memory. Saving a new script clears any previously derived downstream fields.

## 2. Scene photography prompt — `s12_scene_photo` (generate, optional)

A scene / environment photography prompt, seeded from the script's scene breakdown. Needs a saved `s7_script`.

```bash
nextu prepare <id> s12_scene_photo
#   → generate the prompt text per contract, then:
printf '%s' "$PROMPT" | nextu save <id> s12_scene_photo --stdin
```

## 3. Derive downstream steps (no generation)

Each reads the saved script and runs Next U's own parser server-side — identical to what the website computes. Nothing for you to write.

```bash
# Only when videoModelOptions indicates requiresStartingFrame:
nextu derive <id> s14_starting_frames   # from Step 4: per-scene first-frame prompts (+ brand-logo injection),
                                        #   scene assets, resets scene index, clears S15 reference selections
nextu derive <id> s16_video_prompts     # from Step 5: per-scene motion / video prompts (+ records source script)
nextu derive <id> s18_music             # from Step 6: background-music prompt (+ lyrics if enabled).
                                        #   If the script has no music / BGM is off, this is a no-op.
```

All three are **video-only** (they refuse on photo/copy projects). Each returns `applied` = the fields written; re-running after the script is unchanged is safe.

## Typical end-to-end

```bash
id=$(nextu create --title "Tiger cap promo" --output video --json | jq -r .id)
nextu extract   "$id" "https://shop.example/tiger-cap"
nextu set-inputs "$id" --category 6
nextu set-settings "$id" --video-model grok --direction imagePromo --video-ar 9:16 --duration 15
nextu prepare   "$id" s7_script            # → generate → save
nextu save      "$id" s7_script --file script.json
nextu derive    "$id" s14_starting_frames
nextu derive    "$id" s16_video_prompts
nextu derive    "$id" s18_music
```

The project — script, scenes, frame prompts, motion prompts, music — is now populated and synced to the user's Next U account. **This is the halfway point, not the finish line:** nothing has been rendered yet. Continue into the production half (SKILL.md §6), which the CLI runs end to end:

```bash
nextu plan "$id"                         # ordered steps + estimated credits + balance (no charge)
# → generate-image (start frames) → generate-video (scenes, in order) → generate-music → compose
```

The user can also open the web app and render there instead — but they don't have to.

## Person & outfit prompts (S10 / S11A) — deterministic derives

When the ad has a spokesperson, two more prompt steps are available as **`derive`** (template fills, no generation):

```bash
# Spokesperson "character identity sheet" prompt. Needs a KOL (set --kol/--name, or attach --role kol).
nextu derive <id> s10_person_photo                       # defaults: bg="pure white", expression="微笑"(smile)
nextu derive <id> s10_person_photo --bg "navy blue" --angles 微笑,開心

# Outfit-change prompt (dress the person in the product). Needs a KOL.
nextu derive <id> s11a_outfit                            # simple (clothing only) or full (clothing + accessories),
nextu derive <id> s11a_outfit --accessories              #   auto-derived from category / uploads, or forced with the flag
```

`s10` mirrors the autopilot exactly; `s11a` mirrors the manual S11A step (which the autopilot deliberately skips because it needs user-supplied outfit references). Both write the prompt back to the project (`personPhotoPrompt` / `outfitPrompt`) — they produce **prompts, not pictures**. Rendering those images is the paid production half, and the CLI does it: `nextu generate-image <id> 11` (person, S11) and `nextu generate-image <id> 112` (outfit-changed, S11B).

## Edit an existing timeline

Use `nextu-cli` 0.2.0 or later. With the selected project ID in `$id`, run
`nextu timeline "$id" --json`. This returns the timeline directly. Inspect
`clips` for missing video before export. Do not regenerate footage for an edit.

Create a JSON patch using the current snapshot. Send it as inline JSON with
`--timeline` or save it as `timeline.json` and run
`nextu derive "$id" s21_edit --timeline '@timeline.json' --json`. Pass just the
patch in the file. The command wraps it in `timeline`. Omit unspecified fields.

Send only the requested changes. Use seconds for all times and one entry per edited position.

- Copy `expectedUpdatedAt` from the latest timeline read. The example assumes a project with exactly two clips and uses a sample timestamp.
- `order` lists **all original zero-based positions once**. Use `clips[].position` from the same **pre-reorder** snapshot, even when a scene appears twice. A position identifies one occurrence. `sceneIdx` identifies the source scene.
- `trimStart` and `trimEnd` are absolute offsets within `sourceDuration`, before speed changes. Keep at least 0.5 seconds or the full source if shorter. `speed` ranges from 0.5 to 2 in 0.01 steps. Each output clip may last up to 600 seconds. To reset an occurrence, send only `{ "position": 0, "reset": true }` for that position.
- `subtitleTrim` uses playback seconds within the retimed clip. Keep it within the clip's visible `span`, allowing for transition overlap. `bgmTrim` uses seconds on the final timeline, including overlaps. Keep at least 0.1 seconds for either window. Use `{ "start": 0.2, "end": 1.5 }`, omit `end` to follow the track end, or send `null` to clear the trim. Trimming music keeps its original clock.
- `bgmVolumeDb` ranges from -60 to +6 dB. `bgmFadeIn` and `bgmFadeOut` each allow 0 to 60 seconds. A returned index of `-1` means automatic selection of the latest available track. Never submit `-1`. To switch music use `selectedBGMIndex` from `availableBGMIndexes`, or `-2` for silence.

In this example the first source is at least 3 seconds long. The first clip moves to second place. Its 2.5 seconds of retained footage play for 2 seconds at 1.25×. Check that the new total allows the requested music window.

```json
{
  "expectedUpdatedAt": 1797420000000,
  "order": [1, 0],
  "clips": [
    { "position": 0, "trimStart": 0.5, "trimEnd": 3, "speed": 1.25,
      "subtitleTrim": { "start": 0.2, "end": 1.8 } }
  ],
  "bgmTrim": { "start": 0.4, "end": 3 },
  "bgmVolumeDb": -14,
  "bgmFadeIn": 0.5,
  "bgmFadeOut": 1
}
```

Check the returned `timeline` for the new order, trims, speed, music, `totalSeconds` and fresh `expectedUpdatedAt`. On a 409 conflict, read again and match the intended clips before rebuilding the patch. After an uncertain response, read back before retrying. Applying the same permutation twice can undo the edit. If the timeline is unavailable, report that the change is unverified. Only compose when the user wants a new master.

## Notes

- If a non-clothing product's script needs "wearable" wording, note that the CLI path uses only deterministic category rules (it never calls a classifier LLM), so ambiguous wearables may need the category set explicitly (`nextu set-inputs <id> --category <apparel id>`).
