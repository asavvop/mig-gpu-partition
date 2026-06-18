Here is the complete, final version of your `README.md` file, updated to explicitly include the MIT License section. You can copy and paste this directly into your repository.

```markdown
# vGPU Multi-Tenant Scheduler Prototype

A local Python/PyTorch prototype demonstrating Kubernetes-style GPU resource isolation and boundary enforcement. This script simulates how fractional vGPU allocation prevents "noisy neighbor" resource starvation in multi-tenant AI environments.

## Overview

In enterprise AI infrastructure, maximizing the ROI of expensive GPU clusters requires high-density resource sharing. However, without strict partitioning, a rogue process can consume all available VRAM, crashing neighboring workloads.

While enterprise data centers use hardware-level partitioning like NVIDIA Multi-Instance GPU (MIG), this repository provides a local software-level simulation using PyTorch's allocator boundaries. It demonstrates the core architectural principle: **enforcement must happen at the boundary before the compute plane is overwhelmed.**

## Core Mechanics

The scheduler uses `multiprocessing` (with the `spawn` start method for CUDA compatibility) to spin up independent tenant workloads. 

Isolation is enforced via:
```python
torch.cuda.set_per_process_memory_fraction(vram_fraction, device=0)

```

This restricts the specific process from allocating beyond its assigned fraction, triggering an internal `RuntimeError` (OOM) if the tenant attempts to breach their quota, while leaving all other tenant workloads completely unaffected.

## Prerequisites

To run this prototype locally, you need:

* A CUDA-capable NVIDIA GPU.
* A Python environment (e.g., Miniforge/Conda).
* `torch` installed with CUDA support.
* If running on Windows, a WSL (Windows Subsystem for Linux) Ubuntu environment is recommended for native multiprocessing behavior.

## Execution

Simply run the scheduler from your terminal:

```bash
python vgpu_scheduler.py

```

## Expected Output

The script executes two scenarios on your local hardware:

1. **Scenario 1 (Alpha):** A compliant workload that requests memory well within its 20% allocated boundary.
2. **Scenario 2 (Beta):** A "noisy neighbor" workload that attempts to burst beyond its 20% limit and is safely intercepted by the allocator.

```text
Detected GPU: NVIDIA GeForce RTX 2070 SUPER - Total VRAM: 8192 MB

--- SCENARIO 1: Compliant Tenant Workload ---
[Tenant Alpha] Initializing isolated workspace. Limit: 20% of GPU.
[Tenant Alpha] Attempting to allocate 1000 MB tensor...
[Tenant Alpha] SUCCESS: Allocated 1000.00 MB. Workload running.

--- SCENARIO 2: Noisy Neighbor Workload ---
[Tenant Beta] Initializing isolated workspace. Limit: 20% of GPU.
[Tenant Beta] Attempting to allocate 3000 MB tensor...
[Tenant Beta] BLOCKED: OOM Error. Tenant attempted to breach their 20% allocation quota!

```

## Architectural Takeaway

By forcing tasks to operate within strict, pre-defined memory fractions, infrastructure teams can safely run multiple distinct agentic or inference workloads on a single piece of silicon without cross-tenant degradation.

## License

This project is licensed under the MIT License - see below for details:

```text
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

```

```

```
