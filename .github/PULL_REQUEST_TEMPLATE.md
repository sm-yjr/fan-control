## Summary

<!-- Briefly describe what this PR changes and why. -->

## Type of Change

- [ ] Bug fix
- [ ] New feature / UX improvement
- [ ] Thermal model / hardware safety change
- [ ] Documentation / build / CI

## Verification

- [ ] `MACOSX_DEPLOYMENT_TARGET=14.0 cargo build --locked`
- [ ] `./script/test_rust.sh` (`fmt`, `clippy -D warnings`, workspace tests)
- [ ] `./script/test_widget.sh`
- [ ] `./script/package_app.sh` & `./script/test_update_runtime.sh` (if packaging/updater affected)
- [ ] Real Apple Silicon hardware verification (note model & macOS version below, or mark as not run)

### Verification Notes

<!-- Note exact scope verified (automated tests vs. real hardware). -->
