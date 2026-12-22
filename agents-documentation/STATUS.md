# Status: resume here

Last handoff: 2026-12-21 (Debian package tests added 2026-12-22; 2.1.0 prepared 2026-12-22)

**Contesta's official pre-release run (2026-12-22): Green.** unit 90/90, RPM 70 checks EL9+EL10, Debian 47/47 with and without OZO_DEBBUILD_PY; version mutant M1 killed. `dpkg-parsechangelog` and `rpmspec -P` clean; built packages report 2.1.0 and GPL-3.0-only. Commela (final wording) and Lawra (licence switch, LICENSE hash checked against a gnu.org capture) reviewed the same day: no blockers.

## 2026-12-22: 2.1.0 prepared; **released 2026-12-22** ([v2.1.0](https://github.com/onezeroone-dev/OZO-Virt-Install/releases/tag/v2.1.0), PR #5, cb64ebd)

Linny prepared **2.1.0** on `development` (uncommitted; the consultant
commits, merges and tags). The human approved the version and the licence
switch. Script behaviour unchanged since 2.0.1.

- **Licence: GPL-3.0-only** from 2.1.0 (past releases keep GPL-2.0-only).
  `LICENSE` is the unmodified GPL-3.0 text (sha256 `3972dc97...6986`;
  gnu.org was unreachable from the workstation, WSL and the lab VM, so it
  came from Debian 13's `base-files` `/usr/share/common-licenses/GPL-3`,
  `dpkg -V` clean, which matches OZO-DEBBuild's LICENSE and AlmaLinux's
  GNU `COPYING` files byte for byte). Script header and SPDX line, spec
  `License: GPL-3.0-only`, `debian/copyright` `License: GPL-3`, README
  License (sections 15 and 16).
- **Version 2.1.0:** spec `Version:` and `%changelog`, script header,
  `debian/changelog` (2.1.0, trixie), CHANGELOG.md (2026-Dec-22).
- **README Prerequisites:** Debian 13 equivalent added (`apt install
  qemu-system-x86 libvirt-daemon-system libvirt-clients virt-install`);
  Debian 13 uses the monolithic `libvirtd`, enabled and started by
  `libvirt-daemon`'s postinst (read from the 11.3.0-3+deb13u3 package, not
  installed live).
- **Tests, ozo-lab-alma10, 2026-12-22:** unit 90/90, 0 skips; RPM package
  test (1.0.1 to 2.1.0, `almalinux:9` and `almalinux:10`) exit 0, 70
  checks; Debian package test 47/47 with and without `OZO_DEBBUILD_PY`.
  rpmlint: EL9 (1.11) warns `invalid-license GPL-3.0-only` (warning only;
  no filter added), EL10 (2.8.0) accepts it.
- Still to do: commit, merge-release v2.1.0 (release notes must say the
  licence changed), then the human builds and signs the RPMs and the DEB.
  Commela's final README pass comes first.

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

- **Linny, next cycle (Contesta's gaps, 2026-12-22):** a licence-agreement unit test (spec `License:` equals each script's SPDX line; `debian/copyright` says `GPL-3` and names common-licenses/GPL-3; LICENSE is version 3). Optional: the RPM lifecycle test checks the installed version.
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
0b. **Done 2026-12-22 (2.1.0):** licence moved to GPL-3.0-only. EL10's rpmlint 2.8.0 accepts `GPL-3.0-only` (no warning); EL9's rpmlint 1.11, which predates SPDX names, warns `W: invalid-license GPL-3.0-only`, a warning that doesn't stop `ozo-rpmbuild.py`; no rpmlintrc filter added. See the 2.1.0 section above.
1. **Kickstart fix:** merged to ozo-kickstart-library's `main` on
   2026-12-07 (PR #3). Wait for the human to confirm the web server has
   pulled it; until then the published guest kickstart works only with
   `VM_BOOT="uefi"`.
2. **Done 2026-12-07:** the human built the 2.0.0 RPMs on both RPMBuild VMs (pull `main`, `./ozo-rpmbuild.sh`; not from a release tarball) and published them.
3. **Linny, small (Contesta's finding 9):** in qcow2 mode the live full
   install only checks the file size; assert `/boot/efi` through
   `virsh domfsinfo` when `OZO_VI_BOOT=uefi`.

## Done but unverified

- (Closed 2026-12-22: the 2026-12-12 repo-rename commits are now covered by the bats unit suite, run on ozo-lab-alma10 for 2.1.0.)
- The central `ozo-rpmbuild.py` with signing on the real build hosts (tested with a throwaway key only).
- A full install on a physical KVM host (nested only), and BIOS with a block
  device (each half covered separately).
- Which edk2 variant `--boot uefi` picks: Contesta saw the OVMF secboot
  loader on Alma 10.

## Open questions

None. Answered by the human on 2026-12-07 (D9).
