# ZoneMinder: our open upstream pull requests

Each patch is one ZoneMinder pull request that upstream has not merged yet,
squashed into a single diff. The first lines of each file give the PR number
and the head commit it was taken from. A patch marked "none yet" is a local
fix with no pull request; its first lines name the commit instead.

| Patch | PR | What it changes |
|---|---|---|
| 0030 | [#9131](https://github.com/ZoneMinder/zoneminder/pull/9131) | Console: the monitor status breakdown gets its own line, with counts that update live |
| 0031 | [#9156](https://github.com/ZoneMinder/zoneminder/pull/9156) | Options to check TLS certificates: per monitor (Verify TLS), and for Janus, go2rtc and RTSP2Web |
| 0032 | [#9159](https://github.com/ZoneMinder/zoneminder/pull/9159) | Camera credentials passed as URL parameters are hidden from users who can't edit the monitor |
| 0033 | [#9160](https://github.com/ZoneMinder/zoneminder/pull/9160) | The 401 for a malformed token no longer names a source file |
| 0034 | [#9162](https://github.com/ZoneMinder/zoneminder/pull/9162) | A stream socket uid list with no numeric uid in it allows only ZoneMinder's own user |
| 0035 | [#9164](https://github.com/ZoneMinder/zoneminder/pull/9164) | The dnsmasq option name check refuses a name ending in a newline |
| 0036 | [#9166](https://github.com/ZoneMinder/zoneminder/pull/9166) | Clear Logs with a filter that isn't JSON clears nothing (it used to empty the table) |
| 0037 | [#9168](https://github.com/ZoneMinder/zoneminder/pull/9168) | Saving or deleting an AI model, dataset or class writes an audit log line |
| 0038 | [#9170](https://github.com/ZoneMinder/zoneminder/pull/9170) | The monitor probe follows redirects only to the camera's own host |
| 0039 | [#9123](https://github.com/ZoneMinder/zoneminder/pull/9123) | go2rtc guide: a go2rtc setup whose API can't run commands, an Apache authorizer (`misc/go2rtc-authz.php`), and an example unit that doesn't run as root |
| 0040 | none yet | Montage: a single monitor in fullscreen keeps its aspect ratio and fits the screen (it was squashed or cut off on screens wider than the camera), and its tile goes back to its size afterwards |
| 0041 | [#8980](https://github.com/ZoneMinder/zoneminder/pull/8980) (draft) | Motion detection on the secondary stream when Analysis Source is Secondary. With Decoding Ondemand the main stream is decoded only for live viewers (keyframes otherwise), which cuts capture load |
| 0042 | none yet | When go2rtc live view fails and ZM_GO2RTC_PATH names a different host than the one the page was opened on, a warning says so (browser console, and ZoneMinder's log for users who may write it) instead of falling back to zms silently. The browser sends the login only to the host it was set for |

## Which builds

They apply in order to master `85e661ed4`, the commit
`zoneminder-1.39.62_pre20261219` builds. 9999 builds master too, so they
apply there until upstream changes the same lines. They don't apply to 1.38.
Don't use this directory on a 1.38 host: the build would fail.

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

0034 changes the comment in `/etc/zm/conf.d/03-stream-socket.conf`; merge it
with `dispatch-conf` or `etc-update`.

0041 is a draft pull request; the patch is its head at the time (first lines
of the file), not a final version. It needs no database change. Per camera:
Analysis Source Secondary, Second Path set to the camera's sub stream, and
Decoding Ondemand. Without a working sub stream, motion detection falls back to
the main stream and logs "motion detection is using the main stream". Zone
thresholds stay as they are. To go back, set Analysis Source to Primary and
Decoding to Always; that setting also works without the patch.

## Dropping a patch

When a PR is merged, drop its patch. To check against an upstream checkout,
`git apply --check -R <patch>` succeeds when the change is already there.
