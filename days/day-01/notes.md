# Day 1 notes — run ClaimDesk the way production runs

## 1. Image size and run user

**Before (starter image):**

```
$ docker images
claimsdesk:before   96d0262bda8b   1.75GB
```

**After (my multi-stage image):**

```
$ docker images
claimdesk:day1   867e06b48cf2   252MB
```

Size before: **1.75 GB** → size after: **252 MB** (about 7x smaller — multi-stage build, small base image, only the needed files copied).

**User the app runs as:**

```
$ docker run --rm claimdesk:day1 whoami
appuser
```

The app runs as **appuser**, not root.

