# qai-appbuilder-wheel (testing-only build)

A locally-built `qai_appbuilder` Python wheel for Linux aarch64 / CPython 3.11.

## Purpose

This exists as a stopgap until [quic/ai-engine-direct-helper#91](https://github.com/quic/ai-engine-direct-helper/issues/91) lands a cp311 Linux wheel upstream. Once that ships, **this repository will be archived** and consumers should switch to `pip install qai-appbuilder` from PyPI.

## What's in the wheel

- BSD-3-Clause Python wrapper code from [`quic/ai-engine-direct-helper`](https://github.com/quic/ai-engine-direct-helper) (commit `942bc0d`)
- Built against Qualcomm AI Runtime (QAIRT) SDK 2.37.1.250807

## Not for production

- Not signed, not audited
- Built by a single person on a single board (Radxa Dragon Q6A, QCS6490)
- Not endorsed by Qualcomm or by the Frigate maintainers
- Use only for evaluation while waiting on the upstream wheel

If you're a downstream packager: please consume the upstream wheel, not this one.

## License

`qai_appbuilder` itself is BSD-3-Clause. See the upstream LICENSE: https://github.com/quic/ai-engine-direct-helper/blob/main/LICENSE
