# Video workflow with NEXT U MCP

Read current descriptors and use `get_project_options` before selecting settings.
This is the dependency order; skip completed steps only when the project and
runtime contracts establish that their outputs are still usable.

For HappyWan or Muse Video 2.0, see [Reference images](#reference-images).
Use `set_project_settings` with the project ID and one model. For example,
`{"projectId":"ID","videoModel":"happywan","videoResolution":"1080p"}` or
`{"projectId":"ID","videoModel":"muse2","videoResolution":"720p"}`.

1. Set product facts and video settings. Use a product URL or website-uploaded
   assets; the remote server cannot read a local file path.
2. Prepare/save `s7_script` using its runtime JSON save-contract and target language.
3. Prepare/save `s8_product_prompt` for product-photo instructions when needed.
   If the chosen direction needs a person, derive `s10_person_photo`; derive
   `s11a_outfit` only for an intended outfit change with required website-uploaded
   references. Do not add a spokesperson to a product-only request.
4. Prepare/save `s12_scene_photo` when the script calls for scene photography.
5. Derive `s14_starting_frames` only when `requiresStartingFrame` is true.
   Derive `s16_video_prompts` and, for requested music, `s18_music` from the saved
   script. Scene indexes start at zero. Do not invent a scene count or infer one
   from a truncated project summary.
6. Call `plan_pipeline`. Report the estimate, balance and warnings. Incomplete
   estimates need prerequisites, then another plan. Obtain authorization for
   paid outputs before starting any generation.
7. Generate required product/person/scene images with `generate_image` steps
   `9`, `11`, `13`, `112` as applicable. Only for models requiring starting frames, use step `15`
   and the corresponding `sceneIndex`. Store each job ID and finish its
   `get_generation` polling before dependent media uses the result.
8. Generate video scenes with `generate_video({projectId, sceneIndex})` in order,
   waiting for each result when the next scene depends on its ending frame.
   Generate requested background music with `generate_music`, then retrieve it
   through `get_generation`. Honor the selected settings and authorized budget.
9. Use `set_project_settings` for subtitle text or enablement before reading
   the timeline. For a new project, `derive_step` with `step: "s21_edit"` alone
   initializes editing defaults. For specific edits follow the procedure below.
10. When the user requests a master, call `compose_video({projectId})`, store its job ID, and poll
    `get_compose({projectId, jobId})`. Composition costs **0 NEXT U credits**;
    paid image/video/music generation is charged when it starts and failures
    are automatically refunded. Return the actual final URL on success.

`get_generation` may write assets back and finalize/refund jobs. `get_compose`
reads the composition status; the worker creates the final master separately.
If a tool returns pending, preserve the IDs and report the pending step after a
bounded polling batch. If it returns failed/canceled, report the actual error;
do not promise a finished asset or blindly start another paid generation.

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

## Edit an existing timeline

Use `get_project({id})` and inspect the timeline. If the connected tools lack
timeline support, stop and ask the user to refresh the connection. If a clip
has no video, report the gap before export. Do not start paid generation to fix it.

Pass the object below as the `timeline` argument of
`derive_step({projectId, step: "s21_edit", timeline})`. Keep the returned project
ID unchanged. Omit fields the user did not ask to change.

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
