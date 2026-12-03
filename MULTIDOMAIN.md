# Multidomain (OCaml 5 SMP) on Unikraft

This records what it takes to run a genuinely multidomain OCaml 5
unikernel (one that calls `Domain.spawn` / `Domain.join`) on the
qemu-arm64 backend, and why each change is needed. The OCaml runtime
itself needs no source change; the blockers are all in the Unikraft
backend configuration and, for an SMP guest, in the Unikraft source.

## Root cause: the backend caps domains to one

The backend environment bakes in `OCAMLRUNPARAM=d=1`
(`CONFIG_LIBPOSIX_ENVIRON_ENVP1`). `d` is OCaml's `max_domains`: with
`d=1` the runtime reserves exactly one domain slot, so the first
`Domain.spawn` finds no free slot (`next_free_domain()` returns NULL in
`runtime/domain.c`) and raises `Failure "failed to allocate domain"`.
The main domain works, so the failure only shows once a second domain is
spawned.

Fix: set `d` to the number of domains the guest should support. The
`qemu-arm64-musl-smp` config uses `d=16`, matching its logical-CPU count.

```
CONFIG_LIBPOSIX_ENVIRON_ENVP1="OCAMLRUNPARAM=d=16"
```

With this alone the domains run and join correctly (the workers are
scheduled cooperatively on the boot CPU; `recommended_domain_count`
stays 1). Bringing the domains up on separate cores additionally needs
stays 1). Bringing the domains up on separate cores additionally needs
the SMP config and the Unikraft fork's SMP work below.

## SMP config (`dummykernel/config/opts/smp`, `qemu-arm64-musl-smp.fullconfig`)

```
CONFIG_UKPLAT_CPU_MAXCOUNT=16
```

Unikraft 0.21.0 derives `CONFIG_HAVE_SMP` from a count above one, and
`olddefconfig` then selects `CONFIG_LIBUKINTCTLR_GICV3=y` and the
`CONFIG_LIBUKLCPU_RUN_IRQ` and `CONFIG_LIBUKLCPU_WAKEUP_IRQ` vectors. Boot
such a guest under QEMU with a GICv3 machine and matching vCPU count, e.g.
`-machine virt,gic-version=3 -smp 4`. (The cooperative-domain case above
boots on plain `-machine virt` with any `-smp`.)

On a macOS host, Unikraft's Makefile has no `olddefconfig` target (it uses
kconfiglib there) and `sed -i` is BSD's, so `make fullconfig` leaves the
concatenated chunks unexpanded and fails. kconfiglib's own
`olddefconfig.py` expands them to the same result as the Linux tool, apart
from its three-line header, through the `scriptconfig` target; then strip
the result with GNU sed as `SED_CLEAN_CONFIG` does:

```
make ... OCUKCONFIGOPTS=smp dummykernel/qemu-arm64-musl-smp.config
cp dummykernel/qemu-arm64-musl-smp.config dummykernel/qemu-arm64-musl-smp.fullconfig
make ... OCUKCONFIGOPTS=smp scriptconfig.unikraft \
  SCRIPT="$UNIKRAFT/support/kconfiglib/olddefconfig.py" \
  Kconfig="$UNIKRAFT/Config.uk"
```

## Unikraft source changes (the Unikraft fork)

Unikraft runs secondary lcpus only through libuklcpu's `uk_lcpu_start` and
`uk_lcpu_run`; the fork ocaml-unikraft is pinned with adds what an OCaml
domain on such a core needs, each change its own commit:

- libuklcpu: a secondary started with the default entry spin-polls its
  run slot with IRQs masked, the slot is a three-state atomic mailbox, and
  the other cores are parked on libukpm's halt and restart events before
  the machine powers off;
- ukallocbbuddy: an IRQ-safe lock around the free lists;
- ukschedcoop: a busy-poll worker scheduler (`uk_schedcoop_set_busy_poll`)
  with a locked run queue, for the scheduler each secondary starts;
- posix-futex: the wait re-checks the word under the list lock, and
  `FUTEX_REQUEUE` is implemented;
- lib-musl (the musl fork): a thread control block initialised on a core
  with no pthread list yet;
- the GCC 15 build fixes (`lib/ukboot/boot.c`, `arch/arm/arm64/Makefile.uk`).

The boot order that the 0.20 fork changed in `plat/kvm/arm/setup.c` is
upstream's on 0.21.0: the boot code sets `TPIDR_EL1` before any C code, and
the GICv3 redistributor reads the per-CPU index from it.

## Verifying

Build the mono `unikernels/bin/smp` example against this backend and
boot it:

```
mrg build -t unikraft unikernels/bin/smp
mrg run   -t unikraft unikernels/bin/smp
# ... joined: main=1346269 A=2178309 B=3524578 -- multidomain OK
```
