# Track Motion on ONVIF cameras

`0020-zoneminder_feat-onvif-relative-moves.patch` is the
ONVIF control branch prepared for upstream (refs ZoneMinder #9092; replaces
the Tapo-only patch that was here before, as the maintainer asked on #9093):

- `ONVIF.pm` gets the eight relative moves (`moveRelUp` ... `moveRelDownRight`),
  so zmtrack.pl (Track Motion) moves the camera; Min/Max Pan/Tilt Range limit
  them, and the Up/Down arrows stop at a set Tilt Range.
- Which way the camera counts its position is learned from the arrows (or a
  short nudge before the first relative move), so a Tapo C520WS, which
  reports tilt upside down, needs no setting.
- Arrows and presets pause motion detection until the camera stops.
- Other firmware (part 4 of the patch, not in the upstream PR yet; found on
  simulated cameras, the C520WS should behave as before): a camera that
  reports MOVING for ever or whose position wobbles, position in degrees or
  0..1 (read from GetNodes), a nudge too small to see (a longer one the other
  way follows), a translation range shorter than -1..1, and a SOAP fault sent
  with HTTP 200 is logged as an error.
- `TapoC520WS_ONVIF` is removed.

Not carried here: the `version.txt` bump and `db/zm_update-1.39.61.sql`. A local
patch that marks the database 1.39.61 would make zmupdate skip upstream's real
1.39.61 update later. So after emerging, by hand:

```sql
UPDATE Controls SET Protocol = 'ONVIF' WHERE Protocol = 'TapoC520WS_ONVIF';
UPDATE Controls SET CanMoveRel = 1 WHERE Protocol = 'ONVIF' AND Name IN ('ONVIF Camera', 'ONVIF');
```

For Track Motion, untick Can Move Mapped on the Control Type (Control tab,
Control Type Edit, Move tab) and set Min/Max Pan and Tilt Step: with Mapped
on, zmtrack.pl sends `moveMap`, an absolute position across the whole travel,
not a centring move. Then restart the monitor's control and zmtrack
(both read the Control Type at start).

Applies (git apply --check) to `abed97c6b` (1.39.60_pre20261212), `ea1144c53`
(1.39.60_pre20261209) and master `8711eff46`. It does not apply to 1.38
(no `db/controls.sql` there, different ONVIF.pm). Drop it once upstream
carries it.
