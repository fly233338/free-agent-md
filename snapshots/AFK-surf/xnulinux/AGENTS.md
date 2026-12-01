<!-- SPDX-License-Identifier: GPL-2.0-only -->
# Working on xnulinux (for agents)

These rules apply to the whole repository. A directory with rules of its own has its own `AGENTS.md`, loaded when tools
touch that directory.

## Repository parts and the license boundary

xnulinux builds XNU from Apple's published sources and runs it as a loadable module inside a stock arm64 Linux kernel
(`README.md`). The Linux side (GPL) and the XNU side (`xnu-ko/`, `xnu-patches/`, `kexts/`: APSL-2.0, and BSD for the
kexts derived from macOS-DroidVM) are kept apart by license and meet only at FKI, the foreign kernel interface.
`LICENSE` lists each directory's license; a file's own `SPDX-License-Identifier` line (checked in CI) decides where
it differs.

- `fki-ko/` is FKI, the GPL module `xnu.ko` runs on. `linux/` is a minimal in-tree driver of the FKI v0 subset only;
  `xnu.ko` does not run on it.
- `xnu.ko` is a non-GPL module. It reaches Linux only through `fki-ko/fki.h` and the module ABI
  (`<linux/module.h>`): no other Linux header, no Linux function other than `fki_*`, and no code copied from the GPL side.
  A Linux service `xnu.ko` needs is added to FKI, on the GPL side, as a narrow semantic call.
- Upstream sources (XNU, the DroidVM toolchain, Mesa, metal2vulkan, Mbed TLS, LLVM) are fetched and patched at build
  time, never committed. Patches to XNU are kept as patch files in `xnu-patches/`.
- No Apple binaries are in the repository or its releases: no kexts, kernelcaches, system disks, trust caches, and no
  prebuilt `xnu.ko` (it is built on the host against the running kernel, `docs/hosted-service.md`). Users bring Apple's
  parts from their own installation; the documentation does not interpret Apple's license for them.
- The host is any arm64 Linux with 4K pages, Linux at EL1 and hardware pointer authentication (`FEAT_PAuth`): `fki.ko`
  refuses a kernel at EL2 (VHE) or a CPU without PAC. Nothing here depends on one particular hypervisor or virtual
  machine monitor; a host-specific integration lives in that host's own project and meets xnulinux at `fki.h`.

## Keeping `AGENTS.md` true

- A change that makes an `AGENTS.md`, `README.md` or a file under `docs/` untrue updates it in the same pull request,
  so the next reader does not act on a stale rule.
- Put a rule or a non-obvious pitfall once, in the narrowest directory's `AGENTS.md`, and say why it holds. Do not repeat
  what the code or its comments already say, and do not sign rules with names or dates: the history has them.
- Pair every new `AGENTS.md` with a one-line `CLAUDE.md` containing `@AGENTS.md`.

## Changes, pull requests and checks

- Write commits and pull requests in English, with `{type}({scope}): {description}` subjects
  (`fix(fki-ko): keep the caller's exception mask`).
- Squash a task into one commit before its first pull request. After the pull request is open, add commits instead of
  force-pushing over them, so review history stays readable. `main` is never force-pushed.
- No dead fallbacks or silently swallowed errors: a failure says what failed and stops. No speculative parameters,
  fields, shims or scripts for a case nothing uses yet.
- Keep tests deterministic: stand-in commands (`tests/scripts/lib.sh`) and fixed inputs, never sleeps, retries or longer
  timeouts to hide a race. A flaky check is fixed at its uncontrolled input, not rerun until green.
- Run the checks of what you change before a pull request: `bash tests/scripts/run.sh` for scripts, the module builds
  (`.github/workflows/modules.yml`) for `fki-ko/` and `xnu-ko/`, `xnu-ko/test/run.sh` for `xnu-ko/`.
- A change to what the hosted system shows (the display, rendering, a kext's visible output) comes with before-and-after
  screenshots of the same scene in the pull request.
- The repository is public. Examples use made-up accounts (`lin@example.com`); never commit credentials, personal email
  addresses, internal machine names or paths from a developer's machine.
