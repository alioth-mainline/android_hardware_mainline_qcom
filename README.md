# hardware/mainline/qcom

Shared mainline Qualcomm components for Android.

## Upstreams

- `hexagonrpc`, `pd-mapper`, `pil-squasher`, `qrtr`, `rmtfs`, `tqftpserv`: https://github.com/linux-msm

`qrtr` also exports `struct qmi_header`, `qril_qmi_get_header()`, and
signed QMI integer types for the aospm qril stack. Existing QRTR users
keep the unprefixed API.

## Rules for maintaining components tracking its upstream

- Changes that are not specific to our mainline Android device trees should be
  submitted to the upstream instead of getting applied in this fork.
- Manage the components with `git subtree`, instead of `git submodule`.
