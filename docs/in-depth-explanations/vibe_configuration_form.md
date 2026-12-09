# VIBE system configuration form

## Overview

The VIBE configuration form allows you to customize your VIBE desktop instance, including resource allocation and session duration.

The form has two modes:

- **Preset configurations**: Select a GPU type (RTX 4090 or RTX 6000 MIG 24g) and the core and memory resources are fixed for that hardware. Only the time limit, number of GPUs, and email notification need to be set.
- **Custom**: Specify all resources manually. When Custom is selected, additional fields appear for account type, QoS, GPU type, cores, tasks, and memory. In this mode, the QoS and GPU type fields update dynamically based on the account you select. All other resource fields must be set manually -- consult the [Instance limits](#instance-limits) table to stay within allowed values.


<!-- ![vibe_menu_application_list](../assets/images/vibe_menu_application_list.png) -->
<div style="text-align: center;">
  <!-- TODO: replace with updated screenshot showing the full Custom mode form -->
  <img src="../assets/images/VIBE_submission_form.png" alt="Centered image" style="display: block; margin: 0 auto;">
  <figcaption> VIBE configuration form.  
  </figcaption>
</div>

Here is an explanation of each field:


### Time limit (hours)

Choose the duration for your VIBE session.

### Instance Size

The primary configuration choice. Three options are available:

| Option | Cores/GPU | RAM/GPU | Max GPUs |
| :----- | :-------: | :-----: | :------: |
| RTX 4090 | 16 | 90 GB | 4 |
| RTX 6000 MIG 24g | 8 | 90 GB | 4 |
| Custom | user-defined | user-defined | - |

Selecting a preset (RTX 4090 or RTX 6000 MIG 24g) configures the core and memory resources automatically. Select **Custom** to specify all resources manually using the fields below.

---

The following fields appear only when **Custom** is selected:

### Account

Choose the appropriate account type based on your use case:

| Account | Description |
| :-----: | :---------- |
| VIBE-USER  | The default account. Display the two types of default configurations for VIBE users |
| gratis  | For testing purposes with limited resources |
| invest  | For those who wants to run the VIBE desktop with their own hardware  |
| paygo   | For users with an independent project wckey. You must supply your project `wckey`[^1] |
| teaching | For teaching or training activities only. You must supply a teaching reservation ID |

### wckey

A valid project identifier for accounting. Required when using the `paygo` account. Leave empty for other account types.

### QoS

The available QoS options are filtered automatically based on the account you select. For the `invest` account, `job_gpu_vibe` is selected by default. The VIBE desktop is currently supported on GPU partitions only; you must select an account and QoS that targets GPU nodes.

VIBE subscribers have the highest priority when requesting resources for the virtual desktop, meaning shorter waiting times and priority access to dedicated VIBE hardware. Note that VIBE hardware may be temporarily used by other QoS queues (such as the preemptable queue); a brief idle period of a few minutes may be needed to reclaim those resources.

Additional details on QoS and their usage can be found in the [UBELIX documentation on QoS](https://hpc-unibe-ch.github.io/runjobs/partitions/#qos).

### GPU Type

The available GPU types are filtered based on the account and QoS selected. VIBE's dedicated GPUs are the `RTX 4090` and `RTX 6000 MIG 24gb`. Each GPU type limits the maximum cores and RAM per GPU -- see the [Instance limits](#instance-limits) table. Additional GPU types may be available under the `gratis` account using the preemptable QoS, subject to standard UBELIX resource policies. For more information, see the [UBELIX documentation on preemptable QoS](https://hpc-unibe-ch.github.io/runjobs/scheduled-jobs/preemption/#preemptable-qos).

---

### Number of GPUs

The number of GPUs to request. Default is 1. This field is available for both preset and custom configurations.

!!! note
    This option is ignored if the selected QoS does not target GPU nodes.

If you are unsure how many GPUs to use, refer to the [guide on determining your resource needs](../how-to-guides/determine-your-resource-needs.md).

### Number of Cores (per task)

*Custom only.* The number of CPU cores reserved for each task. Total CPU cores = **Number of tasks** x **Number of Cores (per task)**.

- For ordinary programs (GUI tools, Python scripts, multi-threaded software): keep **Number of tasks** at 1 and enter the total cores you need here.
- For MPI programs: this is the number of threads each MPI process may use. In RELION, this corresponds to "Number of threads".

### Number of tasks

*Custom only.* The number of separate processes running in parallel, each with its own allocated cores and memory.

- For ordinary programs: keep this at 1.
- For MPI programs: set this to the number of MPI processes you will start (e.g. `mpirun -n N`). In RELION, this is "Number of MPI procs". MPI cannot start more processes than tasks.

!!! example
    RELION with 3 tasks and 2 cores per task: set MPI procs = 3, threads = 2 --> 6 total CPU cores.

### Memory per Core (GB)

*Custom only.* System RAM (not GPU memory) allocated per CPU core. Default: 4 GB. Total RAM = **Number of tasks** x **Number of Cores (per task)** x **Memory per Core**.

!!! example
    3 tasks x 2 cores x 15 GB = 90 GB total RAM.

### Session Configuration

*Custom only.* Select **Advanced Settings** to access the Environment Setup text area.

### Environment Setup

*Custom only.* Load additional software modules or define environment variables to apply when your session starts. For example:

```
module load CUDA
module load Anaconda3
```

!!! Warning
    Modifying the session configuration may cause unexpected behavior. Only use this option if you know what you are doing. Contact the VIBE support team for guidance.

### Email On Start

Check this box and provide a valid email address to receive a notification when your queued session starts. Useful when your session may wait in the queue.

## Instance limits

The maximum instance size depends on the GPU you select. The table below shows the configuration limits for VIBE dedicated hardware:


=== "VIBE subscription"

    |  GPU type        | Number of cores | RAM size (GB) per GPU | Number of GPUs | Time in hours |
    | :------------- : | :-------------: | :-------------------: | :------------: | :-----------: |
    |      RTX 4090    |        16       |          90           |       4        |       24      |
    | RTX 6000 MIG 24G |        8        |          90           |       4        |       24      |


=== "VIBE test (Temporarily available only)"

    1. Using the preemptable queue: 1 hour per session, max 4 GPUs. Any GPU listed on UBELIX, subject to availability. Standard UBELIX RAM and CPU limits apply.

    2. Using your own wckey: 1 hour per session, max 4 GPUs. GPUs are limited to those accessible from your wckey project. Standard UBELIX RAM and CPU limits apply.

<!-- === "hardware"

    |  GPU type        | Number of cores | RAM size (GB) per graphic card | number of GPUs | Time in hours |
    | :------------- : | :-------------: | :----------------------------: | :------------: | :-----------: |
    |      RTX 3090    |        4        |            60                  |        16      |        1      |
    |      RTX 4090    |        16       |            90                  |         4      |        1      |
    | RTX 6000 MIG 24G |        8        |            90                  |         4      |        1      |
    |     A100         |        20       |            80                  |         1      |        1      |
    |     H100         |        16       |            90                  |         1      |        1      |
    |     H200         |        16       |            90                  |         1      |        1      | -->



---

## Note on storage options

VIBE offers by default the same storage capacity offered by UBELIX. Read more on the storage quota and the different storage options from the [UBELIX documentation](https://hpc-unibe-ch.github.io/storage/).



[^1]: For more details, refer to the [Pay-as-you-go (PAYGO) Scheme](https://hpc-unibe-ch.github.io/costs/payg/) from UBELIX.
