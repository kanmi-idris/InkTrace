# Silent Dictation GitHub issue #1: build failure

Captured: 2026-12-02
Issue: https://github.com/oliverbhull/silent-dictation/issues/1

## Report and reply

The issue author reports that `./build.sh` failed while Swift tried to initialize the build system. The error text includes “Unknown error parsing property list.” The report does not name the author's Xcode version. The repository README lists `./scripts/build.sh`; the issue does not say whether `./build.sh` is shorthand or a local wrapper. [src-2026-12-02-006]

A commenter asked which Xcode version the reporter used. The commenter said the build worked on Xcode 27 and included a successful `./scripts/build.sh` output. [src-2026-12-02-006]

## Status and evidence boundary

GitHub marked the issue `Backlog` when inspected. The issue remains open in the page snapshot. This records two different user reports. It does not show the failure is universal or that Xcode 27 fixes every environment. I did not run the build. [src-2026-12-02-006]
