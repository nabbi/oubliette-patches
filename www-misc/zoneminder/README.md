# ZoneMinder: open upstream pull requests and local fixes

Each patch is either one ZoneMinder pull request that upstream has not merged
yet, squashed into a single diff, or a local fix. The first lines of each file
say which.

| Patch | PR | What it changes |
|---|---|---|
| 0040 | none yet, issue [#9171](https://github.com/ZoneMinder/zoneminder/issues/9171) | Montage: a single monitor in fullscreen keeps its aspect ratio and fits the screen (it was squashed or cut off on screens wider than the camera), and its tile goes back to its size afterwards |

## Which builds

The patch applies to master `1b31512e6`, the commit
`zoneminder-1.39.64_pre20261229` builds. 9999 builds master too, so it applies
there until upstream changes the same lines. It doesn't apply to 1.38 or to
older snapshots. Don't use this directory on those hosts: the build would fail.

## Dropping a patch

When a PR is merged, drop its patch. To check against an upstream checkout,
`git apply --check -R <patch>` succeeds when the change is already there.
