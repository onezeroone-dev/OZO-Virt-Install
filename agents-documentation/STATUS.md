# Status: resume here

Last handoff: 2026-12-21 (Debian package tests added 2026-12-22)

Version **2.0.0** was released on 2026-12-07 ([v2.0.0](https://github.com/onezeroone-dev/OZO-Virt-Install/releases/tag/v2.0.0); PR #3, 20ff587). It
was prepared as 1.1.0; the human renumbered it 2.0.0 on 2026-12-07 (D8).
Existing configurations keep working.

## 2026-12-21: RPM builds moved to the central ozo-rpmbuild.py

The human decided (OZO-RPMBuild DECISIONS.md D3) that one script,
`ozo-rpmbuild.py` in the private OZO-RPMBuild repository, builds every OZO
package. This repo's `ozo-rpmbuild.sh` and its build-script bats tests are
gone; `ozo-rpmbuild.json` (tarball files and rpmlintrc) is all that is left
here, checked by `tests/unit/ozo-rpmbuild-json.bats` (needs python3). The
package test now needs `OZO_RPMBUILD_PY` set to the path of
`ozo-rpmbuild.py`, and fails without it. Build on a host:
`./ozo-rpmbuild.py --clone-dir ~/Git/OZO-Virt-Install` from the OZO-RPMBuild clone,
on a clean `main` level with `origin/main`. **Merge order:** `main` must
carry `ozo-rpmbuild.json` before the central script can build it; no
release is needed for that, so it can ride along with the next one.

**2026-12-22, Debian 13 package (Linny):** `debian/` and `ozo-debbuild.json`
(committed 2026-12-21) now have tests: `tests/unit/ozo-debbuild-json.bats`
(unit suite 90/90 on ozo-lab-alma10) and the opt-in Debian package test
`OZO_VI_INTEGRATION=1 bash tests/integration/deb-package-test.sh` (47/47 in a `debian:13` container, with and without
`OZO_DEBBUILD_PY`). README has a Debian 13 install section (marked "coming":
the APT repository at `https://repositories.onezeroone.dev/deb` isn't live
yet) and the new test commands; CHANGELOG has an Unreleased line. Guest builds on a Debian KVM host aren't tested. Details:
KNOWLEDGE.md, "Building the DEB". **Merge order:** `main` needs `debian/`
and `ozo-debbuild.json` before `ozo-debbuild.py` can build a signed package.

- **2026-12-06 cycle (D2):** review, first test suite, every confirmed bug
  fixed; the serious one: a name clash no longer destroys and undefines the
  existing guest. In-use block devices refused; modular libvirt sockets;
  errors logged; `VM_CPU` and `VM_OSINFO`. Reviews:
  [CODE](REVIEW-2026-12-06-CODE.md), [SECURITY](REVIEW-2026-12-06-SECURITY.md),
  [LICENCE](REVIEW-2026-12-06-LICENCE.md), [TESTS](REVIEW-2026-12-06-TESTS.md).
- **2026-12-07, the human's decisions (Linny):** log tag `ozo-virt-install`
  (D3); unsafe configuration files refused (D4); `VM_BOOT="uefi"` (D5; no
  `bios` value, which fails on EL10's libvirt; unset is BIOS as before);
  qcow2 file disks under `/var/lib/libvirt/images` with `VM_DISK_SIZE` (D6);
  `/usr/sbin/ozo-virt-install` link (D7). The kickstart library's guests now
  use `reqpart` (its D17), so full installs work on BIOS and UEFI.

**Contesta's official run (2026-12-07): Green.** Unit 94/94 on AlmaLinux
10, Debian 13 and a clean non-root container; package test EL9 and EL10
(link and `qemu-img` checks); live full install UEFI + qcow2 7/7 (ESP made
by `reqpart`, checked by hand). Linny's earlier full installs: BIOS + qcow2
and UEFI + loop device, 7/7 each. Her findings 2 (hollow `VM_DISK_SIZE`
format test), 3 (cleanup sparing another guest's file) and 7 are fixed and
proven against her mutants: unit 96/96 on both VMs. After the renumbering
the package test's hard-coded version was replaced by the spec's; package
test passes on EL9 and EL10.

## Blocker

None. The RPM build waits on the human (steps 1 and 2).

## Next steps

0. **2.0.1 released 2026-12-07** ([v2.0.1](https://github.com/onezeroone-dev/OZO-Virt-Install/releases/tag/v2.0.1), PR #4). Built and published by the human on 2026-12-07; the 2.0.0 RPMs were removed from the public server as superseded. The human builds by pulling `main` and running `./ozo-rpmbuild.sh`.
   **2.0.1 (2026-12-07, D10):** the published 2.0.0 RPM had 0775
   `/usr/share/doc/ozo-virt-install` and `/usr/share/licenses/ozo-virt-install`, caused by the build
   hosts' deliberate default ACL on `/srv/rpmbuild`. Fixed with
   `%defattr(-,root,root,0755)`; `ozo-rpmbuild.sh` now also lints the built
   RPM (filters in `ozo-virt-install.rpmlintrc`, each deliberate); the package test
   applies a default ACL as a regression test. **Contesta 2026-12-07: Green
   and sound**: unit 100/100 on ozo-lab-alma10 and ozo-lab-debian13,
   package test 70 checks on EL10 and EL9; the tests fail on 2.0.0 and on 2.0.1 without `%defattr`;
   the built-RPM lint stops the build before signing.
0b. **Next pass (the human, 2026-12-07; not urgent):** the RPM build warns
   that `GPL-2.0-only` is not a valid licence. The human thinks both
   hosts warn (to check), so it isn't only EL9's older rpmlint; the
   licence list each rpmlint uses is a **Hypothesis**. Get the exact
   message from each host, then either filter it in `ozo-virt-install.rpmlintrc` for 1.x only or
   use the identifier each release expects; keep the licence itself
   GPL-2.0-only. Linny, with Lawra on the wording.
1. **Kickstart fix:** merged to ozo-kickstart-library's `main` on
   2026-12-07 (PR #3). Wait for the human to confirm the web server has
   pulled it; until then the published guest kickstart works only with
   `VM_BOOT="uefi"`.
2. **Done 2026-12-07:** the human built the 2.0.0 RPMs on both RPMBuild VMs (pull `main`, `./ozo-rpmbuild.sh`; not from a release tarball) and published them.
3. **Linny, small (Contesta's finding 9):** in qcow2 mode the live full
   install only checks the file size; assert `/boot/efi` through
   `virsh domfsinfo` when `OZO_VI_BOOT=uefi`.

## Done but unverified

- **2026-12-12, repo rename (unverified by bats):** the GitHub repo is now `OZO-Virt-Install`
  (was `ozo-virt-install`); the spec `URL:` field, script header links and
  agents-documentation now use the new name. Package, script, command and
  log-tag names are unchanged. Checked in WSL AlmaLinux-10: `bash -n` and
  ShellCheck pass (only the existing SC1091 note), spec URL reads back. The
  bats unit suite was not run (the lab VM was being reinstalled): run it on
  `ozo-lab-alma10` before the next release.
- The central `ozo-rpmbuild.py` with signing on the real build hosts (tested with a throwaway key only).
- A full install on a physical KVM host (nested only), and BIOS with a block
  device (each half covered separately).
- Which edk2 variant `--boot uefi` picks: Contesta saw the OVMF secboot
  loader on Alma 10.

## Open questions

None. Answered by the human on 2026-12-07 (D9).
