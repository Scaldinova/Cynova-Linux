# Cynova Linux: Project Plan

*Draft v2 · November 29, 2026*

## 1. Vision

**Simple by default, transparent underneath.**

Cynova Linux should be easy enough for everyday work and setup, while keeping the freedom to dive into how the system runs, packages, and boots. It starts as an Arch-based derivative and moves, one layer at a time, toward its own packages and tooling.

**Principles (draft)**

1. Everything the GUI does is visible and reversible in the terminal.
2. Settings live in plain, documented config files, never a hidden database, and the GUI never overwrites hand edits.
3. Safe to break: snapshots before updates and rollback from the boot menu.
4. Teach as it goes: explain what each setting does and why.
5. Earn independence slowly: replace one layer at a time and test after each step.

## 2. Decisions so far

- **Name:** Cynova Linux. A quick search found no existing distro by that name, but that is not trademark clearance (see Phase 7).
- **Base:** Arch Linux, as a derivative first.
- **Long-term route:** replace Arch's packages, keys, and tooling gradually until fully independent.
- **Desktop:** Veil, a Rust-based Wayland desktop made by a friend who is happy for Cynova to use it. It will be renamed soon, so Cynova must not hard-code its name or paths (see section 4).
- **Language:** Rust for Cynova's own tools.
- **Channels:** Edge (rolling) and Stable (a tested snapshot).
- **Tools to build:** a `cynova` command-line tool and a settings app.
- **Installer:** Calamares.
- **Safety net:** btrfs snapshots with rollback (tooling still to be verified).
- Kingston Bundy / Liam Scaldinova (Same Person) owns the project. MIT License for now.


## 3. Open decisions

- [ ] Who is the first user: you, new Linux users, or your coworkers? Veil is keyboard-first, so this matters more now.
- [ ] How do Cynova and your friend's own OS plans (AbyssOS, a Limine fork, a custom kernel) fit together: partners, one project, or separate?
- [ ] Does Veil suit everyday users? Use it for a week, check how it handles mouse use and floating windows, and decide whether to ship extra defaults or a simpler fallback.
- [ ] Veil's license: the MIT license is not final, so decide what you need from it (confirmation in writing, and fork rights).
- [ ] Filesystem (btrfs or ext4), bootloader (GRUB, systemd-boot, or another), and display manager (velogin)
- [ ] Where to host repos, ISOs, and the website.

## 4. About Veil

Veil is a Rust, Smithay-based Wayland desktop that your friend builds alone, and it already covers most of what a shell needs. This section combines his answers with what I read in the repo.

**What your friend said**

- He is fine with Cynova using Veil.
- The MIT license is not final. Forks and patches are welcome.
- Release plan: for now, package whatever is current. After the rebrand he will cut official releases, each tested for stability first.
- Settings live in a TOML config file. Because the name is changing, the paths will change with it, and may change again as he keeps working.
- He is the only developer and has plenty of free time.
- Requirements: the user must be in the `input` group. There are no external dependencies, but have libseat installed (not enabled).

**What the repo shows**

I read the [README](https://github.com/TheHolyVeil/veilTDC), the install script, and the workspace Cargo.toml. GitHub blocked automated access to the folder pages, so I did not read the individual crates.

- The README says the name 'veil' is due to change. It also warns that its config documentation may be out of date and points to the default config.toml as the reference.
- The workspace already has crates for the compositor (veil-host), bar, notifications, launcher, on-screen display, power menu, lock screen, screenshots, a polkit agent, IPC, login, config, and a settings app (veil-settings).
- Config is TOML at \~/.config/veil/config.toml and reloads while running. The workspace uses toml\_edit, which preserves comments when editing.
- It uses Smithay with DRM, GBM, and EGL backends, XWayland, and Vulkan through wgpu for GPU rendering. The libseat feature is not switched on.
- The workspace lists the evdev crate, which suggests direct input-device access and would explain the input group requirement. Verify this in the code.
- The install script downloads a prebuilt veil-host binary (x86\_64 or aarch64) to /usr/local/bin, plus a session script and a veil.desktop file for Wayland sessions.
- The login manager, Abyss (package velogin), uses PAM and systemd. The README has you disable getty@tty1 and enable velogin.service.
- The release build uses fat LTO and one codegen unit, so builds are slow.

**His own roadmap**

The README describes a full stack of his own: a Limine-fork bootloader, a custom kernel, an Arch-based operating system (AbyssOS), a login manager, and Veil as the desktop. That overlaps with Cynova, so settle how the two projects relate before you invest further.

**Things to sort out**

- **Overlap with AbyssOS:** decide with your friend whether you partner, merge, or stay separate, and agree on branding and who maintains which packages.
- **Fit for everyday users:** Veil is minimal, keyboard-first, and opt-in. Cynova promises ease by default, so test Veil for a week and decide what onboarding or defaults you need.
- **Settings app:** veil-settings already exists. Read it before building another one.
- **Security:** members of the `input` group can read raw input from every input device, which makes it a keylogging risk (general knowledge, so verify). Ask whether libseat, through seatd or systemd-logind, could replace this requirement later.
- **Rename churn:** package names, binary names, config paths, and session files will change. Use `provides`, `conflicts`, and `replaces` in your PKGBUILDs, keep paths in one place in your own tools, and plan a config migration.
- **License:** ask for the final license in writing and keep a copy of the LICENSE file from the exact commit you ship.
- **One maintainer:** agree on what happens if he stops, and how you submit patches.
- **Dependencies:** he says there are none beyond libseat. Check with `ldd` on a built binary and with the Cargo features. From the dependency list I would expect to need Vulkan drivers (GPU rendering), an Xwayland binary (X11 apps), and PAM (login), but that is inference.

**Questions to ask your friend**

- [ ] What will the new name be, and when does the rebrand land?
- [ ] Could veil-host print its config path and reload the config from the command line?
- [ ] Will the config get a version number, so the settings app can migrate old files?
- [ ] Is veil-settings meant to be the official settings app?
- [ ] Could libseat replace the input group requirement later?
- [ ] How should Cynova and AbyssOS relate?
- [ ] When will the MIT license be final, and can it be confirmed in the repo?

**What it means for the plan**

- Package Veil from source with your own PKGBUILD, built in a clean chroot and pinned to one version. Treat names and paths as temporary until the rebrand, then use only his official releases.
- The installer adds new users to the `input` group and installs libseat.
- The settings app edits Veil's TOML with a comment-preserving editor, finds the config path through veil-host probe (check that it reports it) instead of hard-coding it, and never overwrites hand edits.

## 5. Roadmap

Do everything in a VM (QEMU or virt-manager) so you can break things freely.

### Phase 0: Foundations (1 to 2 weeks)

- ☐ Fill in the open decisions in section 3.
- ☐ Write a one-page vision with your top five principles and your first user.
- ☐ Create a project repo and a build journal.
- ☐ Agree with your friend how Cynova and his own OS plans fit together (section 4).

*Milestone:* a vision page you're happy with and a written agreement with your friend on how the projects fit together.

### Phase 1: Learn the base

- ☐ Command line and Bash: [LearnLinuxTV Bash course](https://www.learnlinux.tv/?p=2326), Linux Journey (linuxjourney.com), OverTheWire Bandit, and ShellCheck (shellcheck.net).
- ☐ Manual Arch install in a VM: [LearnLinuxTV Arch guide (2026 update)](https://www.learnlinux.tv/?p=7266) with the Arch Wiki Installation guide open. Older option: [LearnLinuxTV Arch page](https://www.learnlinux.tv/tag/arch-linux/). Also [EndeavourOS Discovery](https://discovery.endeavouros.com/?p=1786).
- ☐ Rust, on its own track: the official Rust Book and Rustlings (not re-checked recently).

*Milestone:* you can install Arch by hand, explain each step, and write a useful Bash script.

### Phase 2: Packaging and your own repo

- ☐ PKGBUILD basics. Videos (I haven't watched them): [Building a package (ABS / makepkg)](https://www.youtube.com/watch?v=HExYZLpqyfk), [PKGBUILD step-by-step](https://www.youtube.com/watch?v=_OgJhPR_CJo), [Creating Packages with Bigpod](https://www.youtube.com/watch?v=ls_hpopfsQU). Reading: [It's FOSS PKGBUILD walkthrough](https://itsfoss.com/create-pkgbuild/) and the Arch Wiki pages on Creating packages, PKGBUILD, makepkg, namcap, and devtools.
- ☐ Read the [Rust package guidelines](https://wiki.archlinux.org/title/Rust_package_guidelines): dependencies are fetched in prepare(), then builds run offline.
- ☐ Package Veil from source (a workspace build with the release profile) in a clean chroot, pinned to one version. Use veil-host-bin from the AUR for reference only, and treat names and paths as temporary until the rebrand.
- ☐ Create your own repo with repo-add and sign it: [Joram's write-up](https://www.joram.io/blog/custom-arch-linux-package-repository), a [signed-repo README](https://git.deuill.org/deuill/archlinux-packages/src/branch/trunk/README.md), and the Arch Wiki pages on custom repos and package signing.

*Milestone:* a VM adds your repo and installs Veil from it.

### Phase 3: ISO and installer

- ☐ Build an ISO with archiso: [How to build the Arch Linux ISO](https://www.youtube.com/watch?v=E23tcO8XHZU) (2021) and the Arch Wiki Archiso page. Many written guides use an old layout (build.sh), so treat the wiki as authoritative.
- ☐ Study Carli on arcolinuxiso.com (videos also on YouTube) and [ArcoLinux in a nutshell](https://www.arcolinux.info/arcolinux-in-a-nutshell/).
- ☐ Add Calamares: ALCI videos, [short](https://www.youtube.com/watch?v=2HI---jyYcI) and [long](https://www.youtube.com/watch?v=RWKFxOhsKcY). Calamares' branding.desc controls the product name, window behavior, and the slideshow, which is a QML file you can start from a template.
- ☐ Read the ISO and Calamares configs from EndeavourOS and CachyOS on GitHub.
- ☐ Make the live ISO and the installed system boot into Veil: ship its session files, install libseat, and add new users to the input group (check the Calamares users module for default groups).

*Milestone:* you install Cynova to a virtual disk from your own ISO and land in Veil.

### Phase 4: Branding and defaults

- ☐ Set os-release, /etc/skel, wallpapers, and defaults.
- ☐ Boot splash: [DebugPoint Plymouth guide](https://www.debugpoint.com/install-plymouth-arch-linux/) and [Baeldung theme article](https://www.baeldung.com/linux/plymouth-themes-splash-screen).
- ☐ Bootloader theme and login screen (velogin from Veil's author, or another display manager).

*Milestone:* from power button to desktop, nothing says Arch except where licensing or package names require it.

### Phase 5: Cynova's own tools (Rust)

- ☐ Snapshots and rollback: automatic btrfs snapshots before updates, with rollback from the boot menu. Verify the tooling first (for example Snapper, snap-pac, grub-btrfs).
- ☐ `cynova` CLI: update, snapshot, rollback, doctor, explain. It prints the underlying commands as it runs, so users learn the system.
- ☐ Settings app: a clean GUI that reads and writes plain drop-in config files and shows the equivalent command or file for each change. Learn [iced](https://docs.iced.rs/iced/) first (its docs assume solid Rust). Reference material: the [libcosmic docs](https://pop-os.github.io/libcosmic/cosmic/), the [libcosmic book](https://pop-os.github.io/libcosmic-book/), and COSMIC's open-source settings app. Check licenses before copying anything; borrow ideas, not code.
- ☐ Read veil-settings first (the repo already has that crate), then coordinate the settings app with Veil's config format.

*Milestone:* a user can change a setting in the GUI, see the file or command it produced, and roll it back.

### Phase 6: Automation and infrastructure

- ☐ Git and CI: the official [Hello GitHub Actions](https://github.com/skills/hello-github-actions) course and [freeCodeCamp's guide](https://www.freecodecamp.org/news/learn-to-use-github-actions-step-by-step-guide/).
- ☐ CI that rebuilds packages and ISOs on every change, with signed repos and hosting. Veil's release build uses fat LTO and one codegen unit, so expect slow, memory-hungry builds.
- ☐ Edge and Stable channels: the [Arch Linux Archive](https://archive.archlinux.org/) keeps daily snapshots of the official repos, and its tool (archivetools) can be run yourself. Freeze a snapshot, test it with Cynova's packages, then promote it to Stable. Mirror anything you depend on, since old packages are removed after a few years.

*Milestone:* pushing a change produces a tested package or ISO without manual steps.

### Phase 7: Legal, community, and alpha release

- ☐ GPL compliance: you must make source available for what you ship (gnu.org/licenses).
- ☐ Trademark search for Cynova in your region, plus the web, GitHub, and DistroWatch.
- ☐ Choose a license for Cynova's own code.
- ☐ Documentation, a forum or chat, and a bug tracker.
- ☐ Release an alpha ISO and collect feedback.

*Milestone:* people outside your circle can install Cynova and report problems.

### Phase 8: Company pilot (later)

- ☐ Write down what your company needs: hardware, apps, updates, support.
- ☐ Pilot on a few machines using the Stable channel.
- ☐ Define a security update process and keep a fallback.

*Milestone:* a few real machines run Cynova Stable for a month without surprises.

### Phase 9: Independence (when everything else works)

Replace one layer at a time. The test at each step: a fresh VM installs and updates fully with every Arch server blocked.

- ☐ Decide your base: C library (glibc is safe, musl breaks many binaries), init system, package manager (adopt one, don't write your own), release model. Study Void, Alpine, and Gentoo.
- ☐ Build a system from source with [Linux From Scratch](https://www.linuxfromscratch.org) (check the site for the current version). Plan how Rust gets bootstrapped, since the compiler needs an existing compiler.
- ☐ Own build system and recipes: study Void's [void-packages](https://github.com/void-linux/void-packages) and Alpine's abuild ([Arch Wiki page](https://wiki.archlinux.org/title/Abuild)). Decide whether to vendor Rust crates or package each one.
- ☐ Own keys and base packages: keyring, mirrorlist, filesystem, and os-release.
- ☐ Own kernel and boot chain (Veil's author plans his own Limine fork and custom kernel, so coordinate rather than duplicate). The kernel's Rust support can be enabled if you want it.
- ☐ ISO tooling independent of Arch: Alpine's [mkimage guide](https://wiki.alpinelinux.org/wiki/How_to_make_a_custom_ISO_image_with_mkimage) is a good model.
- ☐ Long-term infrastructure: build farm, mirrors, signed ISOs, and security tracking. Rust programs bundle their crates, so a vulnerable crate means rebuilding every package that uses it.
- ☐ Cutover: rebuild everything from your recipes, swap keys and branding, turn off the Arch repos, then replace bigger pieces only if your design needs it. Give users a migration path.

*Milestone:* Cynova installs and updates entirely from your own repos and tooling.

## 6. Risks and how to handle them

- **Scope creep:** the phases are ordered so each one produces something that works. Don't start the next phase early.
- **Depending on a friend's project:** one maintainer, a pending rename, and a license that is not final. Settle license, naming, and fork rights early, and pin versions.
- **Overlap with his own OS plans:** agree how the two projects relate before investing in branding.
- **Rename churn:** keep Veil's names and paths out of your own code and handle them in packaging.
- **The input group:** it exposes raw input devices to the user. Ask about libseat as a replacement.
- **Security responsibility:** as a derivative you inherit Arch's fixes. Once independent, you own all of it, so pilot carefully.
- **Rolling-release breakage:** the Stable channel exists for this.
- **Name and trademark:** check before investing in branding.
- **Rust toolchain and crate supply chain:** pin versions and track what each package contains.
- **Burnout:** keep a build journal, ship small, and celebrate each milestone.

## 7. Notes on sources

Links were gathered through searches and not all were opened in a browser. If one fails, search the title. Veil details come from your friend's answers and from his README, install script, and workspace Cargo.toml on GitHub, which I read; I did not read the individual crates, and the README warns it may be out of date. Items marked 'not re-checked' or 'verify' come from general knowledge and should be confirmed before you rely on them.
