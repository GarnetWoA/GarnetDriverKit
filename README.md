# Garnet driver kit

Use the integration checkout's `docs/DRIVER_KIT.md` for prerequisites,
device data, signing and recovery. Keep private inputs and outputs out of Git.

Run `python3 -I build.py --help` here or from `tools/qc-drivers` in the
recursive integration checkout. Standalone development uses sibling
`GarnetWoA` for PC tools and AMSSStats, `GarnetPower` and `FT3683Touch`
for driver sources, and `GarnetKit` for their toolchain. AMSSStats needs
the SDK and WDK under the integration checkout's `tools/kmdf_toolchain`.
In a recursive checkout all components come from its pinned submodules.

Use a fresh private `--out-dir` and a populated `cache/` for offline work.
Missing cache entries trigger downloads. A full reference check needs
`--verify-against`, `--firmware-dir` and `--glink-active-dir` including
the two registry captures (`qcGLINK.reg`, `QCOM0684-DeviceParameters.reg`).
The three locally built drivers are unsigned; check them separately.
