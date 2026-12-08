# Pre-show audiovisual checklist

This checklist is intended for theatre and live-event operators preparing an Inkue workspace on the actual show computer. Run it during rehearsal rather than during a performance.

## 1. Prepare a rehearsal copy

- Save a copy of the workspace and keep the corresponding media files available locally.
- Open the copy on the show computer; verify that each audio, video and image cue can locate its media.
- Connect the intended audio interface, projector and any HDMI adapters before starting the checks.

## 2. Verify audience output

- On Windows, check that the projector is configured as an extended display, not a duplicate of the operator display.
- Select the intended fullscreen output in Inkue and play a test image. Check that it appears only on the audience display.
- Run a representative image-to-video and video-to-video sequence. Watch for unexpected black frames, incorrect scaling or abrupt transitions.
- Check the output again after disconnecting/reconnecting the projector in rehearsal, especially if the operating system changes the display order.

## 3. Check the sound and cue sequence

- Verify the actual output device and channel routing with the venue sound system at a low volume first.
- Play representative audio and video cues; confirm that levels, fades, trim points and loops behave as intended.
- Run GO, Pause/Resume and Stop on the rehearsal workspace. Check Auto-Continue and Auto-Follow chains at their intended points.
- Practise the emergency Hard Stop (double Escape) before the audience arrives.
- Use Show Mode (F5) to check that cue names and numbers are easy to read at the operator position.

## 4. If something fails

Record the Inkue version, OS, GPU/audio interface, media format and exact cue sequence. Include expected versus actual behaviour and whether the problem can be reproduced in a small rehearsal workspace. Collect the application log via **File → Logs… → Open folder**. Remove private information from logs before sharing them.

For a confirmed, reproducible defect, report the findings in the [issue tracker](https://github.com/FonograF/Inkue/issues).

This is a proposed operator checklist, not a claim that every configuration has been tested.
