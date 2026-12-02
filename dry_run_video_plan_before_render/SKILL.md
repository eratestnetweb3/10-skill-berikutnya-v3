# Dry-Run a Video Plan Before Rendering

## Lock the inputs before you simulate

- Run the dry-run only from locked inputs and hold it when any input is missing.

- Require a locked character sheet and a locked background and location sheet before you simulate a single beat.

- Require a locked transcript with timecodes, a locked voice assignment for every speaker and a story object map with start and end positions for every prop.

- Never treat a rendered video as a substitute for the locked plan and never simulate from old video frames.

## Audit every reference image by eye before you simulate

- Open and inspect every reference image and background still yourself before you simulate a single beat.

- List every prop, object, piece of text and wall detail you can see in each image and compare that list with the background sheet claim for that image.

- Treat a sheet claim as unproven until your own inspection matches it and never trust a written description alone.

- Check each visible item against the forbidden props list for the project and flag any forbidden item as a critical violation.

- Retire a reference image that contains a forbidden item and never use it again for any scene.

- Hold the dry-run when any reference image is uninspected or mismatched and fix the reference before you run the dry-run again from the start.

- Never rely on a negative prompt to remove an item that is present in the reference image.

## Build the per-beat table

- List one beat at a time in timeline order and give each beat its scene, timestamp, speaker and voice id, dialogue text, visible speaker, non-speaker mouth and gesture state, object action, object start and end positions, trigger, guard band and ducking, verdict and reason with a fix.

- Write every object action as a complete chain from attention to reach to contact to grasp to use to release or put-down and flag any step that is missing.

- Check that no state change happens behind a cut and name the beat that changes each tap, prop, soap bar and towel from one state to the next.

- Check that every hand action window lasts at least 1.5 seconds and flag any shorter window as a violation.

- Check that no action starts before its dialogue or story trigger and that no action is sped up to fit a shorter window.

## Test the violation cases

- Test a voice swap, a voice overlap, a non-speaker mouth moving, an object that teleports or vanishes, an action before its trigger, a hand passing through an object and a background that does not match the story.

- Test a missing put-down for every object that is picked up and a missing take for every object that is used.

- Mark the dry-run HOLD when one critical violation appears and fix the transcript or the shot plan before you run the dry-run again from the start.

- Never carry a pass forward from an earlier dry-run after a fix and never start a render while a critical violation is open.

## Mark what the plan cannot prove

- Mark phoneme lip-sync as TIDAK DAPAT DIVERIFIKASI until render frames exist and never claim it as LOLOS from audio or from a plan alone.

- Mark any other check that needs render frames the same way and list it as unproven in the report.

- Write a dry-run report with a verdict of LOLOS or GAGAL or TIDAK DAPAT DIVERIFIKASI for every beat and present it to the user before any render.

- Record render budget approval as a separate approval and never assume it from a passing dry-run.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the audio mix and timeline audio QC before the render when dialogue timing, guard bands, overlap and ducking matter.

- Approve one short test clip before a long render when the render takes tens of minutes or spends a limited video budget.

- Keep the locked transcript, character sheet, background sheet and story object map beside the dry-run report so a later revision can reuse the same targets.
