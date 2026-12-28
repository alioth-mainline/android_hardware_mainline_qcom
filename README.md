# hardware/mainline/qcom

Shared mainline Qualcomm components for Android.

## Upstreams

- `hexagonrpc`, `pd-mapper`, `pil-squasher`, `qrtr`, `rmtfs`, `tqftpserv`: https://github.com/linux-msm

## Rules for maintaining components tracking its upstream

- Changes that are not specific to our mainline Android device trees should be
  submitted to the upstream instead of getting applied in this fork.
- Manage the components with `git subtree`, instead of `git submodule`.
