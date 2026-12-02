# Verify Rendered Video Before Delivery

## Measure the file first

- Run a media probe on the finished file before you call it delivered and record duration, resolution, frame rate, frame count, file size and loudness.

- Compare each measured value with the value in the approved script or treatment and treat any mismatch as a blocking failure.

- Check every source clip the same way before you assemble it and record its duration, resolution and frame rate beside the target values.

- Check that an assembled file uses the part of each source clip that holds the scripted action and never assume the first seconds hold it.

## Sample frames and sound

- Extract still frames near the start, middle and end of every clip and inspect character shape, clothing, glasses, hair, background, props and on screen text in each frame.

- Treat a character who drifts from the approved character sheet in any sampled frame as a blocking failure and name the frame and the drift.

- Listen to the full audio of every clip from start to finish and do not rely on a waveform, a transcript or an estimate of lip sync.

- Confirm dialogue starts at the scripted time, stays clear above music and ends inside the clip.

## Check dialogue and story steps

- Confirm that only the speaking character speaks in each clip and that no other character voice overlaps that line.

- Measure each speaking voice against its locked voice profile and treat two characters who share one base timbre as a blocking failure.

- Walk through the scripted actions in order and confirm each one appears on screen in its own moment.

- Confirm that a prop or action shown in the script is picked up, used and put down in a plausible order and never appears already in a hand without being picked up.

- Confirm that music, sound effects and voice match the locked style for the project and name any reused asset from another project.

## Hold or fix before you deliver

- Write a short verification report with the measured values, the sampled frame times, the listening result and a pass or fail for each check.

- Hold the file when any blocking check fails and tell the user which checks failed and what you will fix.

- Fix the failed clip or assembly, then run every check again from the start and do not carry a pass forward from the earlier version.

- Deliver the file only after the new report shows every blocking check passing and include the measured duration, resolution, frame rate and loudness in the delivery message.

- State plainly what you did not verify when a check was impossible and do not present the file as fully verified in that case.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to approve one short test clip before a long render when the render takes tens of minutes.

- Split a long assembly into scene checks first and run the full file check only after every scene passes.

- Keep the approved script, character sheet and style lock beside the verification report so a later revision can reuse the same targets.