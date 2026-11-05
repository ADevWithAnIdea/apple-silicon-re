# Misc Apple Silicon Reverse Engineering Resources

Everything here is clean room, nothing tainted

## Directory

```
├── agx-re: submodule containing G16/G17 AGX experiments, purely LLM written
├── docs: documentation *for humans* to read
├── isp_data: calibration tables extracted from Apple's camera daemon
├── llm_docs: a collection of LLM written docs, not auditted for completeness, correctness, or readability by humans
├── traces: MMIO traces and shared memory snapshots
└── README.md: this file
```

## Legal

Copyright (c) 2026 Cody Ho

If a subdirectory contains its own license + legal text, then that license
shall take precedence over the policy defined below.

Unless otherwise noted, all materials in this directory shall be licensed as
follows:

- **Code** — all source, scripts, and machine-readable data (Python, Objective-C,
  C, shell, `.metal` shaders, XML encoding tables, and hex/byte-trace captures) is
  licensed under the **GNU General Public License v3.0** (`GPL-3.0`); full text in
  [`LICENSE.GPLv3`](LICENSE.GPLv3).

- **Documentation** — all prose docs
  are licensed under **Creative Commons Attribution-NonCommercial-ShareAlike
  4.0 International** (`CC-BY-NC-SA-4.0`); full text in
  [`LICENSE.CC-BY-NC-SA-4.0`](LICENSE.CC-BY-NC-SA-4.0).

The files in `isp_data/` are considered uncopyrightable hardware facts. Thus,
they are placed into the public domain following the LICENSE.UNLICENSE.
