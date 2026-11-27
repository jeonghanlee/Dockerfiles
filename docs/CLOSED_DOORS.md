# Closed Doors

Candidates that were examined and deliberately left unchanged. They are not
work items and never become milestone rows. Each entry records the verdict, the
premise behind it, the evidence, and when it was decided, so a later review can
close the same door in seconds instead of re-opening the investigation.

Open work lives in the canonical Work Register, not here.

## `pcre2-devel` stays in the rocky8 image

Status: Keep (examined, no action)
Decided: 2026-07-18
Evidence carried by: commit 5c186b4

Premise: the package prune removed the PCRE1 family from rocky8, and
`pcre2-devel` looked like the same kind of surplus. It is not removable in
isolation. A `dnf repoquery --whatrequires pcre2-devel` by name returns nothing,
but the package is pulled in as a capability dependency of `libselinux-devel`,
which the image needs. Removing it would take `libselinux-devel` with it.

Verdict: leave it installed. Its presence is a transitive consequence of a
required package, not surplus that survived the review. A future runtime-only
image without the dev toolchain would not carry it at all, which is where the
question properly belongs.

## `systemd-devel` stays in all three images

Status: Keep (examined, no action)
Decided: 2026-08-14
Evidence carried by: this commit

Premise: the package prune never examined `systemd-devel`, so it was an open
question rather than a settled one. Two observations were taken.

Nothing in the shipped EPICS tree links `libsystemd`. Scanning every shared
object and executable in the 1.2.2 distribution trees found zero references in
both `rocky-8.10/7.0.10` and `debian-13/7.0.10` (274 files each), while the
control term `libevent` was found 19 and 12 times respectively, so the scan was
reading what it claimed to read.

No IOC currently tracked at this site uses it either. Sweeping the 40 IOC
directories present in the `alliocs` working tree at `/data/gitsrc/alliocs`
found 6 matches for the systemd family, all unrelated: 4 are word fragments
inside APC PDU SNMP MIB object names, and 2 are host-level network tuning
notes. The control term `asyn` matched 4924 times in the same sweep, which is
what shows the sweep was reading IOC sources rather than silently skipping
them. Note that the count is of directories on disk, which exceeds the repos
listed in that repository's `IOC_REPOS` manifest; the sweep covered what was
present, not what the manifest declares.

Limit of that evidence: those 40 IOCs are the set this site tracks today, not
the set of everyone who builds against these images. The images exist to
compile consumer IOCs whose contents are not known in advance, so an absence
observed in one site's current tree cannot establish that no future or
off-site consumer needs the headers.

Verdict: leave it installed. The saving is one development header package,
while removing it would silently break any consumer that does need systemd
headers, and no evidence available here can rule that out. Revisit only if the
image is redefined so that its consumers are a known, closed set - which is
what a runtime-only image without a toolchain would be.

## The gate accepts both `DT_RPATH` and `DT_RUNPATH`

Status: Keep (examined, no action)
Decided: 2026-07-19, re-observed 2026-08-14
Evidence carried by: this commit

Premise: the container gate checks that shipped binaries carry a non-empty
`$ORIGIN`-relative runpath so the tree stays relocatable. At distribution
1.2.1 the rocky binaries were observed emitting `DT_RPATH` while debian emitted
`DT_RUNPATH`, attributed to the rocky toolchain not defaulting to
`-Wl,--enable-new-dtags`. The gate was briefly suspected of failing rocky for
that reason, and was written to accept either tag.

Re-observed at 1.2.2 on 2026-08-14: all three images now emit `DT_RUNPATH`
only. Scanning the shared objects under `/opt/epics` with `readelf -d` found
16 `RUNPATH` and zero `RPATH` in each of debian13, rocky8, and rocky10. Why the
rocky output changed between 1.2.1 and 1.2.2 is not known here; the linker
flags belong to the upstream `EPICS-env-distribution` build, not to this
repository.

Verdict: nothing to change. The distinction never affected relocation, since
both tags are `$ORIGIN`-relative, and the gate accepts either - which is why
the change in upstream behaviour passed unnoticed and cost nothing. Keep the
gate tolerant of both rather than narrowing it to whatever the current
toolchain happens to emit.

## The Dockerfile header `version` stays separate from `IMAGE_VERSION`

Status: Keep (examined, no action)
Decided: 2026-09-05
Evidence carried by: commit e27224a (the header became 2.0.0 with the
distribution rewrite); the seven files carrying the header block

Premise: each EPICS Dockerfile now shows two version numbers, the
`#  version :` header (2.x) and `ARG IMAGE_VERSION` (1.x), and a reader could
take them for one concept drifting apart. They are two axes. The header is the
file-generation marker of a repository-wide author/email/version block shared by
seven files, including `gate.bash` and `docker_builder.bash`; it moved
0.0.3 -> 0.0.4 -> 2.0.0, so it bumps on meaningful change, and 2.0.0 marks the
distribution-consuming rewrite. `IMAGE_VERSION` is the published image series,
deliberately restarted at 1.0.0 when the tag was split from `DIST_VERSION`.
Nothing reads the header; the ARG is what the workflow publishes.

Verdict: keep both. Relabeling or removing the header in four files would break
the seven-file convention to cure a cosmetic ambiguity, and syncing it to
`IMAGE_VERSION` would conflate two different things. The header follows its own
rule instead: 2.1.0 for this generation's s6 and version-split additions, with
`gate.bash` at 0.3.0 for its new supervision check.

Re-observed on 2026-11-11: 23 tracked files carry the header block - the six
development Dockerfiles at 2.3.0, the 12 runner and slim Dockerfiles and the
mdBook Dockerfile at 0.2.0, `docker_builder.bash` and `check_versions.bash` at
0.2.0, `gate.bash` at 0.8.0, and `release.bash` at 0.10.2. The image versions
moved out of the Dockerfiles into `configure/VERSIONS`, so a Dockerfile no
longer shows the second number at all, and the premise of the ambiguity is
gone. The verdict stands: the header stays a file-generation marker, separate
from `IMAGE_VERSION`.

Re-observed on 2026-11-26: 25 tracked files carry the header block - the five
development Dockerfiles that gained build tools (`debian13`, `rocky8`,
`rocky10`, `ubuntu24`, `ubuntu26`) at 2.5.0 and `debian12/Dockerfile`, which was
not part of that change, at 2.4.0; the 12 runner and slim Dockerfiles, the
mdBook Dockerfile, the `debian13-epics-recceiver-test` Dockerfile, and
`check_versions.bash` at 0.2.0; `docker_builder.bash` at 0.3.0, `gate.bash` at
0.8.0, `footprint.bash` at 0.1.2, and `release.bash` at 0.11.0. Each header
moved when its file changed in a meaningful way. `footprint.bash` and the
`debian13-epics-recceiver-test` Dockerfile were added after the previous record
and carry their own numbering. The verdict stands.
