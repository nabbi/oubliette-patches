# Track Motion on the Tapo C520WS control

`0020-zoneminder_feat-tapo-relative-moves.patch`
adds the eight relative moves (`moveRelUp` ... `moveRelDownRight`) to the
`TapoC520WS_ONVIF` control as ONVIF RelativeMove. zmtrack.pl (Track Motion)
sends these when the control type has Can Move Relative and not Can Move
Map; without them zmcontrol logs "does not implement 'moveRelRight'" and the
camera never follows motion. Set up the control type with Can Move
Relative, Can Move Map off, and Min/Max Pan and Tilt Step as a percentage of
the camera's travel (default 10).

Needs a ZoneMinder whose zmtrack.pl sends relative moves (master since
`8facf2ea0`, 2026-11-19); 1.38.x still sends `movePseudoMap`. Not upstream
yet; drop it once ZoneMinder carries the same commands.

The directory is unversioned so the patch follows every zoneminder you
emerge (Portage has no version wildcards for user patches). It applies to
1.38.6 and the 1.39 snapshots; on 1.38.x it is inert.
