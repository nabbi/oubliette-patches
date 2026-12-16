# Track Motion: keep a moving object in the middle

Two patches, each adding an option under Options > System, off by default.
They apply on their own or together; together works best.

## 0020: aim ahead (`ZM_TRACK_LEAD`)

`0020-zoneminder_feat-track-motion-lead.patch` changes zmtrack.pl (Track
Motion) to aim the camera where a moving object will be, not where it was seen:

- After each move ZoneMinder resets its reference image with the object in it,
  so the alarm centre sits between where the object was and where it is, and
  moves at half its speed. The shipped zmtrack.pl steps after that centre, so the
  camera trails the object by more each move. The patch allows for that.
- It skips the first half second after each move (see 0021 for why those
  centres are wrong).
- It fits a line through about half a second of alarm centres, works out the
  speed, and aims where the object will be halfway to the next move. Centres
  that do not fall on a line get no correction, a slow object gets no lead, and
  the lead is at most a quarter of the picture.
- Each move comes up to a second later than without the option.

## 0021: centre of the whole alarmed area (`ZM_TRACK_WHOLE_AREA`)

`0021-zoneminder_feat-track-whole-area.patch` changes zmc (C++). With the Blobs
check method the alarm centre Track Motion turns to is the middle of the zone's
largest blob. Right after the reference reset the changes inside a moving
object break into pieces, and the strip of background the object uncovered is
often the largest blob, so the camera turns towards the object's trailing edge.
With the option on the centre is the middle of every blob that passed the
zone's blob filters (the other check methods already work this way). The cost:
a second moving thing in the same zone pulls the centre towards it.

With both options off, ZoneMinder behaves as before.

## Results

On simulated PTZ cameras, a target crossing at a middle speed, the mean distance
from the target to the picture's centre (pan units, half the picture is 0.25),
two runs each:

| Target | Track Delay | Neither | 0020 lead | 0021 whole area | Both |
|---|---|---|---|---|---|
| textured square | 1 | 0.092 | 0.053 | 0.047 | 0.029 (69% lower) |
| textured square | 2 | 0.111 | 0.060 | 0.070 | 0.039 (65% lower) |
| flat red square | 1 | 0.066 | 0.056 | 0.047 | 0.029 (55% lower) |

The worst error with both went down from 0.14-0.19 to 0.08-0.11. The lead alone,
on a flat square, also gave 47% lower for a slow target and 24% for a fast one,
where the shipped code lost the target 2% of the time and the patch did not. Not
yet tried on a real camera.

## Using it

1. After emerging, add the new options to the database: `zmupdate.pl -f`.
2. Options > System: tick `ZM_TRACK_LEAD` and `ZM_TRACK_WHOLE_AREA`.
3. Restart ZoneMinder (zmtrack.pl and zmc read the options when they start).

To compare, change one option at a time and restart.

Track Motion itself has to work first. The control needs relative moves (Can
Move Relative on, Can Move Mapped off; with Mapped on, zmtrack.pl sends an
absolute position, not a centring move). Max Pan/Tilt Step should be the share of
the travel that moves the picture by half its width/height, and Track Delay long
enough for the camera to finish moving. The lead is worked out in pixels and
turned into steps the same way as the shipped code's moves, so a badly set step
range throws it off just as much. `ZM_TRACK_WHOLE_AREA` only matters for zones
using the Blobs check method.

To watch what it does, turn on debug for `zmtrack_m<monitor id>`: each move logs
`Lead: centres ...` and one `Lead: axis ...` line per axis (centre, speed, how far
ahead, the point aimed at).

## Which builds

Both apply, in order, to master `e70bd8f47` and to `abed97c6b`
(1.39.60_pre20261212); 0021 also applies without 0020. ONVIF cameras need
relative moves in the ONVIF control, upstream since `3b9e34cb1` (#9094), so with
ONVIF use 9999 or a later snapshot. They do not apply to 1.38 (different
ConfigData.pm.in): don't use this patch directory on a 1.38 host, the build would
fail. Not filed upstream yet.
