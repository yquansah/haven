Do a static performance tuning review of the CPUs in a Linux machine and report what you find. "Static" means how the machine is built and configured, not how it performs under load.

If you can run commands on the machine, collect the facts yourself. If you can't, give me one read-only shell script that gathers everything listed below, then wait for me to paste its output.

## Rules

- Stay read-only. Don't change settings, load modules, update firmware or microcode, install packages, reboot, or run benchmarks. Recommend changes instead of making them.
- Try without root first. If something needs root, tell me what it would add and ask before using sudo.
- Label every answer as **measured** (read from this machine), **inferred** (deduced from something measured), **looked up** (vendor document or web), or **unknown**. Never fill a gap with a typical value.
- A source that is missing or unreadable is unknown. It doesn't mean zero, disabled or unaffected.
- Never cite an erratum, advisory or BIOS release note from memory alone. Find the document and link it. If you can't search, say so, and give me the exact identifiers to look up.
- Leave out serial numbers, asset tags and hostnames.

## First, check the context

Find out whether this is bare metal, a VM or a container (`systemd-detect-virt --vm` and `--container`; without that tool, look for the `hypervisor` CPU flag, `/.dockerenv` or `/run/.containerenv`).

- **VM:** the CPU count, topology, caches, clock speed and microcode version are what the hypervisor presents, and may not match the hardware. The host's BIOS and errata still matter, but you can't see them from here. Report the guest's view.
- **Container:** `/proc/cpuinfo` and `lscpu` usually describe the host, while the CPU quota and cpuset describe the container. Report both.

## Questions

### 1. How many CPUs are available for use? Are they cores or hardware threads?

Use `lscpu` and `lscpu -e`, plus `online`, `offline`, `present`, `isolated` and `nohz_full` in `/sys/devices/system/cpu/`. Report:

- **The hierarchy:** sockets × cores per socket × threads per core = logical CPUs. What Linux calls a CPU is a hardware thread when SMT is on. Two threads on a core share its execution units, so they are not worth two cores.
- **What is usable:** compare `nproc --all` (installed) with `nproc` (allowed for this process), and list CPUs that are offline or isolated. Neither figure reflects a cgroup CPU quota, which is covered in question 10.
- **SMT:** `smt/control` and `smt/active`. The values `off` and `forceoff` mean the OS disabled it. `notsupported` can mean the CPU lacks it or the BIOS turned it off, so check the spec page.
- **Mixed core types:** check for `/sys/devices/cpu_core` and `/sys/devices/cpu_atom` (Intel P-cores and E-cores), or groups of CPUs with different maximum speeds or cache sizes. Report each type separately.

### 2. Are GPUs or other accelerators available and in use?

- **Available:** `lspci -nnk` for display (class 03xx) and processing accelerator (class 12xx) devices, plus `/dev/dri`, `/dev/accel`, `/dev/kfd` and `/dev/nvidia*`. Also look for on-chip accelerators such as Intel QAT, DSA and IAA, and for AI instructions such as AMX or AVX-512 in the CPU flags.
- **Usable:** a device needs a bound kernel driver ("Kernel driver in use"), and compute work also needs its runtime (CUDA, ROCm, oneAPI).
- **In use:** `nvidia-smi`, `amd-smi` or `rocm-smi`, or `/sys/class/drm/card*/device/gpu_busy_percent`. This is a snapshot, so 0% now doesn't mean it is never used. Seeing other users' processes may need root.

Separate display-only and integrated GPUs from compute devices. An integrated GPU shares power and memory bandwidth with the CPU. For a discrete device, compare the current and maximum PCIe link width, and give its NUMA node. Link speed can drop at idle, so a low reading isn't a fault by itself.

### 3. Is the CPU architecture single-processor or multiprocessor?

Give the number of sockets, and state the terms you use: a one-socket machine with several cores is still a multiprocessor to the OS. Then describe what sits between the CPUs: NUMA nodes, dies and shared L3 groups (`physical_package_id`, `die_id` and `cluster_id` in `/sys/devices/system/cpu/cpu*/topology/`, and `/sys/devices/system/node/`). Say which boundaries make communication between cores slower.

### 4. What size are the CPU caches, and are they shared?

Use `lscpu -C` and `/sys/devices/system/cpu/cpu*/cache/index*/` (`level`, `type`, `size`, `shared_cpu_list`). For each level, give the size per instance, the number of instances, the total, and which CPUs share an instance.

Don't quote the L3 total as if every core could use it. Many CPUs split L3 into separate groups, and a core fills only its own group's share.

### 5. What is the clock speed? Is it dynamic, and are the dynamic features enabled in the BIOS?

Read `/sys/devices/system/cpu/cpufreq/policy*/` and report:

- **Speeds:** the base speed (`base_frequency` if present, otherwise the spec page), the maximum boost (`cpuinfo_max_freq`), and the allowed range (`scaling_min_freq` to `scaling_max_freq`). An allowed maximum below the hardware maximum is a software cap. The current speed is only a snapshot.
- **Control:** `scaling_driver`, `scaling_governor`, `energy_performance_preference`, and any daemon that sets them (`power-profiles-daemon`, `tuned`, TLP).
- **Boost:** `cpufreq/boost`, or `intel_pstate/no_turbo` (1 means turbo is off).
- **Idle states:** `cpuidle/current_driver` and `current_governor`, and each state's `name`, `latency` and `disable` under `cpu0/cpuidle/`. Deep states save power but add wake-up latency.

With `intel_pstate` or `amd-pstate-epp` in active mode, the `powersave` governor still reaches full speed. The hardware picks the speed, guided by the energy preference. Don't report it as a CPU stuck at low speed.

The BIOS setting itself is usually not visible. Working boost in the OS shows the BIOS allows it. Boost being absent shows only that something disabled it: the BIOS, the OS, the hypervisor, or a CPU without the feature.

### 6. Which other CPU features are enabled or disabled in the BIOS?

Check `/sys/class/firmware-attributes/*/attributes/*/current_value` first, which some Dell, Lenovo and HP systems provide. Otherwise infer from effects, and label it inferred:

- SMT, disabled cores (compare the core count with the spec page), and boost
- C-states and the power or performance profile (`/sys/firmware/acpi/platform_profile`)
- Virtualization (`vmx` or `svm` flag, and any "disabled by BIOS" message in the kernel log) and IOMMU (`/sys/kernel/iommu_groups`)
- Sub-NUMA clustering (Intel SNC, AMD NPS)
- Power limits (`/sys/class/powercap/*/constraint_*_power_limit_uw`)

Hardware prefetchers, determinism modes and similar settings usually can't be seen from the OS. For those, tell me where to look: the BMC on a server (Redfish `/redfish/v1/Systems/<id>/Bios`; ask me before using credentials), or the BIOS setup screen. Don't decode raw EFI `Setup` variables, because their layout is undocumented.

### 7. Does this processor model have known performance issues? Are they in the errata sheet?

1. **Identify the CPU exactly:** vendor, family, model and stepping from `/proc/cpuinfo`. Linux prints them in decimal and vendor documents use hexadecimal, so give both.
2. **Find the errata document for that family and model:** Intel calls it a "Specification Update", AMD a "Revision Guide", and Arm an "Errata Notice". If the vendor hasn't published one for this model, say so.
3. **Pick out what matters:** errata that affect performance, or whose workaround does, and that apply to this stepping. Give the erratum number, the effect, and whether it is fixed by microcode, BIOS, the OS or not at all. Many errata concern correctness or rare conditions, so don't list them all.
4. **Check security mitigations separately:** read `/sys/devices/system/cpu/vulnerabilities/*`, the `bugs` line in `/proc/cpuinfo`, and `mitigations=` in `/proc/cmdline`. These are often the larger cost. List the active ones, say which kinds of work they slow down (system calls, context switches, VM exits), and flag any marked `Vulnerable`. Don't recommend disabling mitigations without stating the security risk.

### 8. What is the microcode version?

Read `microcode` in `/proc/cpuinfo`, and check that every CPU reports the same one. Look in the kernel log (`journalctl -k -b` or `dmesg`) for whether the OS updated it at boot or it came from the BIOS, and check which microcode package is installed.

Compare it with the vendor's latest for this exact family, model and stepping. An installed package doesn't prove it contains an update for this CPU. If no public list covers the model, say the comparison is unknown.

### 9. Does this BIOS version have known performance issues?

Read the system, board, and BIOS vendor, version and date from `/sys/class/dmi/id/`. Look up the system or board vendor's download page and release notes. Report the latest version, how far behind this machine is, and any newer note about performance, power, boost, memory or microcode. On AMD, note the AGESA version if the vendor lists it.

Also search the kernel log for `Firmware Bug` and `disabled by BIOS`. An old BIOS date isn't a performance issue by itself, and "no known issue found" isn't the same as "no issue".

### 10. Are there software-imposed CPU limits? What are they?

- **Kernel parameters:** `maxcpus=`, `nr_cpus=`, `nosmt`, `isolcpus=`, `nohz_full=`, `idle=` and similar in `/proc/cmdline`.
- **cgroup quota:** `cpu.max` for the current cgroup and every ancestor. Quota ÷ period is the limit in CPUs, and the lowest one wins. `max` means unlimited. `nr_throttled` in `cpu.stat` shows whether a limit has been hit since the cgroup was created. On cgroup v1, read `cpu.cfs_quota_us` and `cpu.cfs_period_us`.
- **cgroup CPU sets:** `cpuset.cpus.effective`.
- **Other cgroups:** scan `/sys/fs/cgroup` for groups with a quota or a CPU set.
- **Affinity:** `Cpus_allowed_list` in `/proc/self/status`, and systemd's `CPUAffinity`.
- **Shares and priority:** `cpu.weight`, `cpu.idle` and nice values matter only when CPUs are contended. They are not caps.
- **Frequency and power caps:** a lowered `scaling_max_freq`, `cpu.uclamp.max`, or a powercap limit reduces speed rather than CPU time.
- **rlimits:** `Max cpu time` in `/proc/self/limits` ends a process after that much CPU time. It doesn't slow it down.
- **Real-time throttling:** `kernel.sched_rt_runtime_us` and `sched_rt_period_us` apply only to real-time tasks.

The affinity, rlimits and current cgroup cover only your own session. For a specific service, read the same files for its process. On a VM, also mention that the provider may impose limits the guest can't see. Steal time in `/proc/stat` is a hint.

## Report

1. **Summary:** two or three sentences on what this machine is and what matters most.
2. **Answers:** a table with one row per question: the answer, and its label (measured, inferred, looked up or unknown).
3. **Findings:** real issues only, each with its evidence, impact and recommended change. A default value isn't an issue by itself. If there are none, say so.
4. **Gaps:** what you couldn't determine, and exactly what would settle it.

Cite a link for everything looked up, and give the date you checked it.
