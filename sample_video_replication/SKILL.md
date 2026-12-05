---
name: sample_video_replication
description: Replicate a supplied sample video as a full-length video by measuring the sample, rebuilding it in fixed-length segments from pose frames and a per-second script, and assembling the segments with the sample's full original audio.
---

# Sample Video Replication

## Measure the sample first

- Measure the sample length and its original audio length before you generate anything.

- Watch the sample from start to finish and write down every movement and pose in order, including the final scene.

- State the tool limit to the user before you build, namely that the generator works from still frames and a written description and does not watch the sample video or hear its music, so a result can come close to the sample but cannot copy it exactly.

- Check whether a locked campaign bible already governs this video, and follow its music and subtitle rules when one does.

## Build every segment from the same references

- Split the sample into segments of about 10 seconds each that together cover the whole sample.

- Extract three or four key pose frames from the sample and use those frames plus one reference image of the character in every segment.

- Write each segment script second by second in the order the movements happen in the sample.

- Send the reference images and the identical character, clothing, accessory and setting wording again in every segment, including extensions and continuations.

- Never build an extension or continuation from a previous output alone, because a snapshot only continuation lets the face and setting drift.

- Apply a body shape or styling tweak only to the video the user named it for, and never carry that tweak into the next sample.

## Assemble the full length without cutting

- Join every segment in order so the final video contains every scene from the sample.

- Use the full original audio from the sample, and loop that audio when the final video runs longer than the audio so the song still plays in full at least once.

- Never cut the final scene or stop the music early to fit a single segment.

- Verify the final length and the audio length before you deliver the video.

## Check frames and recover from a failed segment

- Check frames from the start, middle and end of every segment for face, clothing, accessories and setting against the sample and against the other segments.

- Rebuild any segment that drifts, using the original reference images again, and do not deliver a drifted segment as final.

- Retry a failed segment generation once with the same brief and references.

- If a segment still has no file after that retry, deliver the rest only as explicitly incomplete and name the missing segment, and offer to build that segment next.

## Assemble with ffmpeg: fit the last segment, keep one frame rate

- Every generated segment comes back at about 10 seconds, even when its scripted remainder is shorter or longer. Fit it to the exact remainder with `setpts` instead of cutting the final scene: speed it up when the remainder is shorter than 10s (for example a 5.58s remainder uses `setpts=0.558*PTS`), slow it down slightly when the remainder is longer than 10s (for example a 10.53s remainder uses `setpts=1.053*PTS`). Tell the user the end runs faster or slower when you do this.

- Check the frame rate of the generated segments with ffprobe before assembling. Keep the final video at that same frame rate (the segments usually come back at 24fps). Do not force 30fps on 24fps segments: the frame duplication makes the end judder. Re-encode the concat at the segments' own frame rate.

- Join with the concat filter, taking video only from the segments and the full original audio from the sample: `[0:v][1:v]...concat=n=N:v=1:a=0[v]`, then map the audio stream separately. Verify the final video duration and audio duration with ffprobe before delivery.

## Talking videos: lip-sync will not match

- When the sample is a talking product demo, the generated mouth will not match the original speech, because the generator does not listen to the audio. State this before building.

- The fix is a separate lip-sync pass on the finished video, not a regeneration. A working route is HeyGen Video Translate with source and target language both set to the sample's language (lip-sync only, original voice kept, no translation, no re-voicing, no embedded captions, original resolution, length adjustment off). HeyGen has no standalone lip-sync tool. Its free plan covers about 3 videos a month up to 1 minute each, but the output carries a HeyGen watermark in the corner; removing it needs the Creator plan. Verify the download actually landed on disk, and tell the user to check their Downloads folder or re-download from the HeyGen video link when the browser cannot confirm the file.

- This machine has no GPU and no torch installed, so local open-source lip-sync (LatentSync needs at least 8GB VRAM, Wav2Lip is impractical on CPU) is not a viable route here.

## Generation limits

- At most 6 successful videos per user message, including rebuilds and videos made by delegated agents. A long sample that needs more than 6 segments cannot be finished in one message: build the first 6 and say so plainly.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a sample has only music and no dance to copy, build freestyle movement that fits the mood of the music instead of claiming a copy.

- When the user needs an exact copy of every movement, say that the closest route is to use the original clip or to film a real person, because the generator cannot watch the sample.

- When a brief driven series has no sample video to replicate, use [AI Video Series Production](~/workspace/custom-skills/ai_video_series/SKILL.md) for that series instead of this sample method.
