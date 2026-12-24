# ZoneMinder: open upstream pull requests and local fixes

Each patch is one ZoneMinder pull request that upstream has not merged yet,
squashed into a single diff. The first lines of each file give the PR number
and the head commit it was taken from. A patch without a pull request is a local
fix; its first lines say so.

| Patch | PR | What it changes |
|---|---|---|
| 0030 | [#9131](https://github.com/ZoneMinder/zoneminder/pull/9131) | Console: the monitor status breakdown gets its own line, with counts that update live |
| 0031 | [#9156](https://github.com/ZoneMinder/zoneminder/pull/9156) | Options to check TLS certificates: per monitor (Verify TLS), and for Janus, go2rtc and RTSP2Web |
| 0032 | [#9159](https://github.com/ZoneMinder/zoneminder/pull/9159) | Credentials in camera URLs are hidden from users who can't edit the monitor, and those in option URLs from users who can't edit System |
| 0039 | [#9123](https://github.com/ZoneMinder/zoneminder/pull/9123) | go2rtc guide: a go2rtc setup whose API can't run commands, an Apache authorizer (`misc/go2rtc-authz.php`), and an example unit that doesn't run as root |
| 0040 | none yet, issue [#9171](https://github.com/ZoneMinder/zoneminder/issues/9171) | Montage: a single monitor in fullscreen keeps its aspect ratio and fits the screen (it was squashed or cut off on screens wider than the camera), and its tile goes back to its size afterwards |
| 0041 | [#8980](https://github.com/ZoneMinder/zoneminder/pull/8980) | Motion detection on the secondary stream when Analysis Source is Secondary. With Decoding Ondemand the main stream is decoded only for live viewers (keyframes otherwise), which cuts capture load |
| 0042 | none yet, issue [#9172](https://github.com/ZoneMinder/zoneminder/issues/9172) | When go2rtc live view fails and ZM_GO2RTC_PATH names a different host than the one the page was opened on, a warning says so (browser console, and ZoneMinder's log for users who may write it) instead of falling back to zms silently. The browser sends the login only to the host it was set for |
| 0043 | none yet, goes on top of #8980 | With Decoding Ondemand, `snapshot.jpg` is there from an event's first frames, made from the secondary stream until the main one has a picture. Without it, zm_detect could get a 404 for the snapshot, and ZoneMinder logged "Can't create frame images from video for this event" |

## Which builds

They apply in order to master `f47395b70`, the commit
`zoneminder-1.39.62_pre20261224` builds. 9999 builds master too, so they
apply there until upstream changes the same lines. They don't apply to 1.38
or to older snapshots. Don't use this directory on those hosts: the build
would fail.

0033-0038 were merged upstream (#9160, #9162, #9164, #9166, #9168, #9170)
and are in that snapshot.

## After emerging

0031 adds a `Monitors.VerifyTLS` column and three options. The PR also bumps
the version to 1.39.63 with a `db/zm_update-1.39.63.sql`. Neither is in this
patch: a local patch that marks the database 1.39.63 would make zmupdate.pl
skip upstream's real 1.39.63 update later. So add both by hand:

```sql
ALTER TABLE Monitors ADD COLUMN VerifyTLS tinyint(1) unsigned NOT NULL default '0' AFTER Pass;
```

then `zmupdate.pl -f` to add `ZM_JANUS_VERIFY_TLS`, `ZM_GO2RTC_VERIFY_TLS` and
`ZM_RTSP2WEB_VERIFY_TLS` (all off by default). New installs get the column from
`zm_create.sql`. If upstream merges the PR, its update file skips a column that
is already there.

0039 changes only the guide and two files under `misc/`, and the ebuild
installs none of them. It is here so the source tree matches the PR. To use
the files, take them from the patch or the PR; the guide says where each one
goes.

0041 is an open pull request; the patch is its head at the time (first lines
of the file), not a final version. It needs no database change. Per camera:
Analysis Source Secondary, Second Path set to the camera's sub stream, and
Decoding Ondemand. Without a working sub stream, motion detection falls back to
the main stream and logs "motion detection is using the main stream". Zone
thresholds stay as they are. To go back, set Analysis Source to Primary and
Decoding to Always; that setting also works without the patch.

## Dropping a patch

When a PR is merged, drop its patch. To check against an upstream checkout,
`git apply --check -R <patch>` succeeds when the change is already there.
