# Faster builds for RE-CS-02

**Actions → Build and release RE-CS-02 on OpenWrt 25.12.7 → Run workflow** offers:

- `variant: both`: builds Standard and NSS in parallel (the default on push).
- `variant: standard` or `nss`: builds only that variant.
- `clean_build: true`: skips restoring and saving all caches for this run. Ccache stays on but starts empty. Old caches are kept.

## What is cached

1. `official/dl`: downloaded sources, shared by both variants. OpenWrt still verifies source hashes.
2. `official/.ccache`: compiler cache per variant, limited to 1 GiB each. A new snapshot is saved after each successful compile.
3. `build_dir/host`, `build_dir/toolchain-*`, `staging_dir/host`, `staging_dir/toolchain-*`: host tools and toolchain, restored only on an exact key match. Built kernel, rootfs and target packages are not restored.

The toolchain key covers tools/toolchain/include/scripts/config/target, the top Makefiles, the resolved config (except package/LuCI/default/version symbols), the runner image version, host package versions, host gcc/libc/Python, architecture and workspace path. Symbols selected by packages that affect the toolchain are still included. The two variants always use separate keys.

Source mtimes are fixed to the OpenWrt commit time so a fresh checkout does not make Make rebuild the toolchain. No stamps are edited and no dependency checks are skipped. The key script itself is hashed. If you change the cached directories, bump the `toolchain-v1` prefix in both restore and save steps.

Caches are saved when the compile step succeeds, even if later firmware checks fail. A release is published only if every job succeeds. GitHub may evict old caches; a cache miss always rebuilds from source.

## Measuring

Each job's Summary shows compile time, time up to the report, cache status and ccache statistics. Queue time is not counted. A first run that fills the cache may be slower. Compare the same variant, commit and runner image between a `clean_build=true` run and a cached run.

When you change only apps, packages or defaults, build just the variant you need. Every successful run on `main` publishes a pre-release, so test it on the router before relying on it.
