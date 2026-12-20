# nidara-repo

A small **pacman binary repository** for [Nidara](https://github.com/nidara-project/nidara-desktop),
GPG-signed, holding six packages:

| Package | What it is |
|---|---|
| **`nidara-desktop`** | The desktop itself, packaged from each release tag. Called `nidara` until v0.10.0; the bare name is now deliberately unclaimed, for a metapackage nobody has decided on yet. |
| **`nidara-installer`** | The graphical installer, built from the same tag as a split package and shipped only on the live medium. A system somebody is using must not carry a program whose job is to erase a disk. |
| **`nidara-apps`** | A metapackage — no files, only dependencies — carrying the **curated application set**: what makes a freshly installed machine usable, as opposed to what the desktop needs to run. |
| **`nidara-system`** | What the product changes about **Arch itself**: the boot splash, the mkinitcpio drop-in, the system defaults. Not the desktop's business — an Arch user installing only the desktop would not want a Plymouth theme. |
| **`nidara-release`** | Two files: `/etc/os-release`, the **product's name**, and `/etc/pacman.d/nidara-mirrorlist`, **this repository's address**. Installing it is what makes a machine call itself Nidara and know where Nidara comes from, so only the ISO's installer asks for it — `install.sh` runs on an Arch somebody already uses and must not rename their operating system. |
| **`yay`** | The installer explicitly installs this AUR helper and `base-devel` on fresh systems. Both can be removed independently of `nidara-system` since version 12. Built here from the AUR's own PKGBUILD at the commit pinned in [`pins.env`](pins.env) (`YAY_AUR_REF`), checksums verified. Nothing Nidara installs by choice comes from the AUR. |

Without this repo, Nidara's installer builds the desktop on every machine (minutes
per install or update). With it, it installs in seconds like any other package.

> `nidara-desktop` and `nidara-installer` are built in the open by the
> [`build-repo` workflow](.github/workflows/build.yml) with the PKGBUILD that ships
> **inside** the release tag pinned in [`pins.env`](pins.env)
> (`packaging/nidara/` in nidara-desktop), so the recipe can never drift from the
> tree it packages — this repo commits nothing about Nidara's layout.
>
> The other three have **no upstream and no tag**, and their PKGBUILDs live here:
> [`packages/`](packages). That is the rule rather than an exception — *this repo
> holds the packages whose content must change without cutting a release of
> something else.* The app set must not force a desktop release, a boot default
> must not require building a 2 GiB image, and a corrected support URL must not
> either.
>
> ⚠️ `nidara-release` moved here from nidara-iso on **2026-08-30**, along with a
> second pin (`NIDARA_ISO_REF`) and a lockstep gate that both went away with it.
> Both existed for one reason: `/etc/os-release` used to carry the product's
> VERSION, that number had to lock to the image repo's tag, and so the package had
> to be fetched from one. [The product no longer has a
> version](https://github.com/nidara-project/nidara-iso/blob/main/PRODUCT.md) —
> the machine is rolling and images carry a date — and nidara-iso is no longer
> tagged at all, which would have left this package unpublishable where it was.

### Who installs which

```
install.sh    → nidara-desktop       never the other four: it runs on an Arch
                                     someone already uses, with their own apps
                                     chosen, their own boot policy and their own
                                     OS name
the ISO       → nidara-desktop       + nidara-installer and the medium's own
              + nidara-apps          kernel, firmware and install tools (which
                                     never reach the installed system). NOT
                                     nidara-release: the live medium keeps its
                                     own "(live)" file. NOT nidara-system: the
                                     medium's boot is mkarchiso's, not ours
the installer → nidara-desktop       what lands on the disk. nidara-release needs
              + nidara-apps          `--overwrite /etc/os-release` the first time
              + nidara-system        (systemd's tmpfiles leaves a symlink there
              + nidara-release       that no package owns)
anyone else   → pacman -S nidara-apps
```

## Use it

Import the repo's signing key (also committed here as [`nidara.gpg`](nidara.gpg)):

```bash
curl -fsSL https://nidara-project.github.io/nidara-repo/nidara.gpg | sudo pacman-key --add -
sudo pacman-key --lsign-key 80B0AC8C36A43611A8619959B06B716279F755A9
```

Add this to the **end** of `/etc/pacman.conf`:

```ini
[nidara]
SigLevel = Required DatabaseOptional
Server = https://nidara-project.github.io/nidara-repo/$arch
```

> On a machine installed from a Nidara image that line is an
> `Include = /etc/pacman.d/nidara-mirrorlist` instead, and the file belongs to
> `nidara-release` — so if this repository ever moves, an ordinary `pacman -Syu`
> carries the new address. A `Server =` written by hand is yours to maintain;
> nothing can correct it for you.

Then:

```bash
sudo pacman -Sy
sudo pacman -S nidara-desktop     # the whole desktop
nidara-setup                      # one-time setup: greeter, services, user config
```

### Signing

The package **and** the repo database are signed by the build workflow with the
project's dedicated key:

```
Nidara Package Signing (nidara-repo)
80B0AC8C36A43611A8619959B06B716279F755A9  (ed25519)
```

The public key ships in this repo ([`nidara.gpg`](nidara.gpg)) and at
`https://nidara-project.github.io/nidara-repo/nidara.gpg`; the private key exists
only as a GitHub Actions secret (plus the maintainer's offline backup) — it is
never in the git history. `SigLevel = Required DatabaseOptional` matches the
official Arch repos' semantics: package signatures are mandatory, the (also
signed) database is verified when the signature is present.

## What's in here

| Package | Upstream | Pinned by |
|---|---|---|
| `nidara-desktop` | github nidara-project/nidara-desktop (release tags) | `NIDARA_REF` |
| `nidara-installer` | the same tag — one PKGBUILD, a split package | `NIDARA_REF` |

That is the whole table — the other three have no upstream to pin — and it was
eighteen rows longer until Nidara **v0.8.0**.
The [Astal](https://github.com/Aylur/astal) service libraries, the
[`ags`](https://github.com/Aylur/ags) CLI and `appmenu-glib-translator` were built
and served here because Nidara needed them and Arch does not carry them. Nidara
absorbed all of it — the application host, the bundler, every service and the PAM
layer are its own code now — and v0.8.0 is the first release whose `depends=()`
names none of them, so they came out with it.

They were kept for one day longer than the code needed them, deliberately:
v0.7.2 still declared all eighteen, and pulling a package the **current** release
depends on would leave that release impossible to install fresh. Machines that
already have them keep them — pacman never removes a package merely because it
left a repo — and Nidara's `nidara-setup` prints the exact `pacman -Rns` line to
clear them, without ever running it for you.

`nidara-desktop`'s PKGBUILD is deliberately **not** committed here: `build-repo.sh` fetches
the `NIDARA_REF` tag's tarball and builds with the PKGBUILD found inside it,
refusing to publish if the tag, its `VERSION` file and the PKGBUILD's `pkgver`
disagree.

That PKGBUILD's `makedepends` are load-bearing, not decoration: the workflow's
build toolchain is **derived** from them by
[`scripts/build-deps.sh`](scripts/build-deps.sh). `build-repo.sh` runs
`makepkg --nodeps` on purpose, so nothing else installs a build dep — **to add
one, declare it in `packaging/nidara/PKGBUILD`** in nidara-desktop, never in the
workflow. With the eighteen gone, that PKGBUILD is the only source left, and
nothing else's toolchain can mask an omission in it.

## Releasing Nidara

Tag `vX.Y.Z` in `nidara-desktop` **first**, then set `NIDARA_REF=vX.Y.Z` in
`pins.env` (one line) and push — CI fetches the tag's tarball, so a pin ahead of
the tag fails. Pushing to `main` rebuilds and republishes the repo to GitHub
Pages. A **pull request** touching `pins.env` or `scripts/` runs the same build
unsigned and without the publish step — prove it there before merging, and note
that a green PR says nothing about the signature: that branch of the workflow
only runs on `main`.

## Build locally

```bash
sudo pacman -S --needed $(bash scripts/build-deps.sh)   # the same toolchain CI installs
bash scripts/build-repo.sh        # builds the package + the repo db into ./x86_64
```

Needs an Arch system with `base-devel`.

### A published filename never changes its bytes

`build-repo.sh` rebuilds every package on every run, and two builds from the same
sources are never byte-identical — makepkg stamps a build date, records the
builder's package list, and writes an `.MTREE` of mtimes. Republishing that under
an unchanged name leaves every warm pacman cache holding a file the database no
longer describes, which pacman reports as a corrupted package (issue #18).

So before signing, each built package is compared against the one already on
Pages. `scripts/pkg-fingerprint.sh` is what "the same" means: every file's path,
mode, type and content, every symlink target, and `.PKGINFO` without its build
date and packager.

- **Same** → the published file is kept, so caches stay valid.
- **Different, under a name that is already published** → the build **fails**.
  An unchanged version means no existing install would ever fetch the change, so
  the fix is to move the version (`pkgver`/`pkgrel`, or `NIDARA_REF`).
- **Not published yet** (404) → nothing to compare; it is built and published.
- **Cannot tell** (Pages unreachable, a 5xx, anything but 200/404, after a few
  retries) → the build **fails**. A check that could not run is not one that
  passed; run it again once Pages answers.

**A version already published from the same commit is reused, not rebuilt.** A
compiled package is not byte-reproducible across toolchains, and the build image
moves, so rebuilding an unchanged release would read as "different content" and
fail every change here that does not move a version (#32). Beside each package
built from the `NIDARA_REF` tag the repo publishes `<name>.source`: the commit the
tag resolved to. When every package of that tag is published with this commit
beside it, they are downloaded instead of built; anything else (not published, no
record, another commit — a force-moved tag) builds and goes through the check
above. `SOURCES_ATTESTED` carries, by hand and with its evidence, the record for
the packages published before there was one. `REBUILD_TAGGED=1` builds anyway.

`PUBLISHED_URL` points the comparison somewhere else; `SKIP_REPUBLISH_CHECK=1`
turns it off for a local build that is not going anywhere.

## License

Repository tooling: GPL-3.0 (see [`LICENSE`](LICENSE)).
