# VPP — CPU & Kernel Tuning

VPP achieves line-rate forwarding by running a busy-poll loop on dedicated CPU cores. For this to work reliably, those cores must be fully isolated from the Linux kernel scheduler and all background interrupt work. The following settings configure both the kernel environment and VPP's own resource allocation.

---

## Kernel CPU Optimizations

```
set system option kernel cpu disable-nmi-watchdog
set system option kernel cpu isolate-cpus '2-3'
set system option kernel cpu nohz-full '2-3'
set system option kernel cpu rcu-no-cbs '2-3'
```

These four settings work together to make cores 2 and 3 dedicated, low-jitter cores that the kernel will not interfere with.

**`disable-nmi-watchdog`** — Disables the Non-Maskable Interrupt watchdog, which periodically fires an NMI on all cores to detect kernel hangs. On isolated cores running VPP's tight polling loop, this interrupt introduces latency spikes and false positives. Disabling it removes that source of jitter.

**`isolate-cpus '2-3'`** — Passes `isolcpus=2-3` to the kernel at boot. The scheduler will no longer place any general-purpose kernel or userspace tasks on these cores. Only threads that are explicitly affined to them (i.e. VPP workers) will run there. This is the most impactful setting for reducing latency variance.

**`nohz-full '2-3'`** — Enables the "full dynticks" (tickless) mode on the isolated cores. Normally, the kernel fires a periodic timer interrupt (HZ tick) on every core — typically 100 to 1000 times per second — to drive scheduling and accounting. On a core running VPP's polling loop, each tick is an unwanted interruption. `nohz-full` suppresses these ticks when only one runnable task is present on the core.

**`rcu-no-cbs '2-3'`** — Offloads RCU (Read-Copy-Update) callback processing away from the isolated cores. RCU is a kernel synchronisation mechanism that periodically runs cleanup callbacks; without this setting those callbacks would interrupt VPP workers even with `nohz-full` active. This offloads that work to the housekeeping cores.

---

## System Optimizations

```
set system option kernel disable-hpet
set system option kernel disable-mce
set system option kernel disable-power-saving
set system option kernel disable-softlockup
```

**`disable-hpet`** — Disables the High Precision Event Timer. While HPET sounds beneficial, it is a shared hardware timer accessed over a slow bus and introduces latency when used as a clock source. Modern systems use TSC (Time Stamp Counter) instead, which is per-core and far faster. Disabling HPET forces the kernel away from it.

**`disable-mce`** — Disables Machine Check Exception polling. MCE is the mechanism by which the CPU reports hardware errors to the kernel. The kernel periodically polls MCE registers, which introduces interrupt overhead on every core. On stable hardware this is acceptable to disable in exchange for reduced jitter; on hardware with known instability, leave this enabled.

**`disable-power-saving`** — Sets the CPU frequency governor to `performance` and disables C-state transitions (deep sleep states). When a core transitions into a C-state and is woken by a packet arrival, there is a wake-up latency of microseconds to milliseconds depending on the depth. VPP's busy-poll model assumes the core is always running at full frequency — power saving states are fundamentally incompatible with this.

**`disable-softlockup`** — Disables the soft lockup detector, a watchdog that fires if a core appears to be stuck in the kernel for too long without scheduling. VPP's polling loop looks exactly like a soft lockup from the kernel's perspective. Disabling this prevents spurious warnings and the associated overhead from cluttering logs and potentially triggering mitigations.

---

## VPP CPU Assignment

```
set vpp settings resource-allocation cpu-cores '2'
```

Assigns core 2 as the VPP worker core. This must match one of the cores isolated above — the isolation setup creates the clean environment, and this setting tells VPP to actually use it. If you have enough traffic to warrant two workers, set this to `'2-3'` to use both isolated cores.

> **Note:** Core 0 is conventionally left as the housekeeping core (running the kernel, system daemons, IRQ processing, etc.) and should never be included in either the isolation set or the VPP assignment.

---

## Recommended Companion Settings

These kernel boot parameters should also be set directly in the bootloader configuration, as some take effect before VyOS's option handling runs:

```
intel_iommu=on iommu=pt
hugepagesz=1G hugepages=4
default_hugepagesz=1G
mitigations=off   # only if the threat model justifies it
```

Verify the configuration is applied after boot:

```bash
# Confirm isolated cores
cat /sys/devices/system/cpu/isolated

# Confirm CPU governor
cat /sys/devices/system/cpu/cpu2/cpufreq/scaling_governor

# Confirm huge pages
cat /proc/meminfo | grep HugePages
```
