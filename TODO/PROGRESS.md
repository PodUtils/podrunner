# Progress

`TODO/INDEX.md` holds 741 entries: 66 open, 53 partial, 26 blocked, 596 done.

This page has the counts, the state, the work order and the questions for
the owner. `docs/HANDOFF.md` has the pins and what is proven. Write the
current state only; git keeps the history.

## State

- The plan is GitHub #1; one entry for each issue. The owner answered DR-1
  to DR-7 and GitHub #8 (`docs/decisions.md`). DR-7 is yes: the live gates
  run on GitHub #74 and #75.
- Milestones: M-A, M-B and L2 hold. M-C and M-D wait for the live gates
  (T-032, T-033; GitHub #74, #75).
- Last release: `v0.1.0-beta.8` (`docs/releases/v0.1.0-beta.8.md`). `main`
  holds later work of the local mode that tests on a development host
  cover.
- CI on `main` is red (T-744): the job `deny` (RUSTSEC-2026-0620), three
  tests of the job `test` under the long TMPDIR of T-740, and the scheduled
  `level2.yml`. podvm `0.2.0-beta.41` and podnet `0.4.0-beta.21` are out
  and not taken (T-745).
- podrunner accommodates each need and ask of githome and cfb (the owner,
  2026-11-18, `docs/decisions.md`, "The needs of githome and cfb"). No
  project has priority over another (the owner, 2026-12-01): this page is
  the only work order of podrunner, and each ask takes its place in it.
  The coordinator is the session of podcrates (COORD-086, GitHub #293).
  The one channel to the other projects is COORD issues.
- The `microvm` kind and the `incus` kind (no NIC, one channel) pass on real
  guests and instances, with an engine, `docker build` and `docker:dind`
  (T-103, T-124, T-157, T-516, T-672). The Incus AppArmor profile before
  6.0.6 and 6.19 refuses runc; podrunner warns of it (T-683).
- Warm units (T-487) run on fake, Incus and microvm. The cache of `serve`
  (T-480) has fake-unit and stub-podvm proof only.
- The hosted Incus snapshot runs rootless Podman with FUSE overlay as
  `runner` (T-674). The report of a root quota failure of the incus kind
  is open (T-482).
- The sidecar of the scale set, with the opt-ins of Q12 (T-518) and Q13
  (T-504), has unit and fake tests only. T-654 covers one retry of a
  first-attempt job that ended with `cache-mismatch`. The live lane is
  T-621. T-622 and T-624 also remain open.
- The state of each issue comes from the record by a tool; the step of the
  hand-written State column is open (T-250, partial).

## Work order

Finish each entry, close it in place, change this page in the same commit,
then take the next one.

1. T-744 (P1): the gate and level2 on `main` are red. Fix the three tests
   under the long TMPDIR, the advisory of `curve25519-dalek` and the
   `corpus` job. The first green `gate.yml` run closes T-741 (the other
   runs of GitHub #384 are green; #384 is closed).
2. T-745: take podvm `0.2.0-beta.41` and podnet `0.4.0-beta.21`, then run
   `runner-image.yml` on both architectures (COORD-254, PodUtils/podvm#671).
   It starts T-681 (the low-space control), T-658 (GitHub #354), T-659
   (GitHub #355) and the pin of T-701 (GitHub #369).
3. The rest of the cache work in T-480 waits for podvm: T-648 (COORD-143,
   #371), T-650 (COORD-141, #368).
4. The open asks of githome and cfb: T-512 (P0): write
   `githome: complete in vTAG` on #292 and #151 only when each ask G-01 to
   G-41 is in a release. It is not: githome has 41 asks, 25 in a release, 10
   partial, 6 open; cfb has 38 clauses, 26 in a release, 6 partial, 6 open.
   The comments of podrunner on #292 and #151 name `v0.1.0-beta.8`. Then
   the partial entries T-497, T-499, T-509 and T-515.
5. Keep the G-09 line on #66 current with the proof of Docker build and
   Docker-in-Docker (done) and the live check (T-040).
6. The local P3 entries: T-656, T-658, T-659, T-609 (the step of
   `runner-image.yml`), T-719, T-742. The P3 groups of the QA rounds:
   T-316, T-323, T-331, T-339, T-637, T-701.
7. The live reports (GitHub #74, #75): T-192 (P1, partial), T-181, T-186,
   T-175 (partial; its step on the test organization is next).
8. The local mode: T-204, T-229, T-242 (partial), T-161 (partial; next, the
   measure of a third-party runner).
9. The hosted snapshot: T-539, T-542, T-555, T-540, T-556, T-579, T-547,
   T-546, T-550.
10. The incus kind: T-482 (COORD-187), T-481. T-261 (partial): the syscall
    tier is off (`SYSCALL_TIER = None`). The fixes of #308 item 1 and #304
    are in the pinned podvm; the fix of the C-build hang (PodUtils/podvm@T-1991)
    is on podvm `main` and in no release. With that release, set the tier
    and run `user-gate.yml`. T-403 (partial) waits for COORD-090 (#300).

Waits:

- podvm: T-685 (COORD-138, #364), T-650 (COORD-141, #368), T-706
  (COORD-144, #372), T-648 (COORD-143, #371), T-649 (COORD-135, #359; route
  A of PodUtils/podvm#672, a release with `--podvm-count-reads`). T-603
  (COORD-147, #378): podvm confirmed it (COORD-267, PodUtils/podvm#693,
  P1); its fix is partial on podvm `main` and needs podcrates `v0.87.0`;
  until a podvm beta names both fixes, podvm advises `--podvm-confine`. The
  copy of the cgroup rule of podvm goes after COORD-137 (#363).
- podcrates: `v0.87.0` is requested and has no tag. Its notes answer
  T-691 (COORD-140, #367), T-707 (COORD-145, #373), T-714 (COORD-146,
  #375) and T-724, T-726, T-732 (COORD-148 to 150, #379 to #381). T-743
  (COORD-151, #383) has no answer.
- podcrates: T-746 waits for the `todo archive` command of `pod-todo`
  (the owner, 2026-12-01).
- The live gates (GitHub #74, #75): T-032, T-033, T-040.
- Other projects: T-543 and T-544 (COORD-103, #313; COORD-106, #316),
  T-558 to T-560 (COORD-106, COORD-107, #317), T-496 (COORD-089, #296 ask
  5), T-545 (a COORD issue to podvm, not written), T-082 (a runner release
  with WebUtilities 8.0.34), T-043 (crates of podcrates), T-199 (a report
  of a user on GitHub #153).
- Partial, closed by their gates: T-001 (closes with GitHub #1), T-009 (the
  live rows wait for T-040).

## Questions for the owner

None is open. `docs/decisions.md` has each ruling of the owner, Q1 to Q13.
