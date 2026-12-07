<p align="center">
  <a href="https://github.com/crom-robotics/CROM">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/crom-robotics/.github/main/profile/media/crom_logo_dark.png">
      <img src="https://raw.githubusercontent.com/crom-robotics/.github/main/profile/media/crom_logo.png" alt="CROM - Critical Robotics Open Middleware" width="640">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/crom-robotics/CROM/actions/workflows/ci.yml"><img src="https://github.com/crom-robotics/CROM/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/crom-robotics/CROM/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/status-early%20development-orange.svg" alt="Status: early development">
  <img src="https://img.shields.io/badge/ROS%202-Rolling-22314E?logo=ros&logoColor=white" alt="ROS 2 Rolling">
  <img src="https://img.shields.io/badge/core-Rust-CE422B?logo=rust&logoColor=white" alt="Core written in Rust">
  <img src="https://img.shields.io/badge/API-Rust%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20Ada%20%7C%20C-CE422B" alt="Rust, C++, Python, Ada and C APIs">
</p>

<img src="https://raw.githubusercontent.com/crom-robotics/.github/main/profile/media/crom_mascot.png" alt="The CROM mascot" width="250" align="right">

## 🦦 CROM

**CROM (Critical Robotics Open Middleware)** brings new capabilities to ROS 2 systems:
fast local communication through shared memory, a simple `get`/`set` programming model,
and tools that show what the system is really doing.

CROM components are ordinary citizens of the ROS 2 graph: they appear as nodes, their
topics show up in `ros2 topic list` and `ros2 topic echo`, and they exchange data with any
ROS 2 node. CROM is built for robots where timing, isolation and predictability matter,
and it is meant to grow next to the ROS 2 software you already have, not instead of it.

> CROM is in its first steps. Interfaces will change, and it is not ready for production.

---

## ⚔️ What it gives you today

- **Shared-memory topics**: data between components of one machine never touches the
  network, and large messages are read in place, without copies.
- **A small API, without callbacks**: a topic holds a value, `set` writes it and `get`
  reads the latest one. The same model in Rust, C++, Python and Ada.
- **Cycles with a contract**: steps at a fixed rate on a consistent picture of the inputs,
  with freshness contracts, real-time scheduling and execution traces.
- **Services and actions that are easy to use**, parameters with a type and limits, a
  life cycle for every component, and TF with lookups that never wait.
- **Part of the ROS 2 graph**: topics, services, actions, parameters, lifecycle and TF
  work in both directions with ROS 2 nodes running `rmw_zenoh`.
- **Isolation**: each writer owns its memory, and when a component crashes the rest
  keeps running.
- **Tools that do not disturb**: `crom ps`, `crom top`, `crom graph`, `crom why`,
  `crom trace`, and `crom bag` to record and play back in the format of `ros2 bag`.

---

## 📦 Repositories

| Repository | Description | CI |
|------------|-------------|----|
| [**CROM**](https://github.com/crom-robotics/CROM) | The middleware: the Rust core, the `cromd` daemon, the `crom` command, the C++, Python, Ada and C APIs, examples and documentation. | [![CI](https://github.com/crom-robotics/CROM/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/crom-robotics/CROM/actions/workflows/ci.yml) |

---

## 🚀 Getting started

```bash
git clone https://github.com/crom-robotics/CROM.git && cd CROM
```

Then follow the [tutorial](https://github.com/crom-robotics/CROM/blob/main/docs/getting-started.md):
two components talking through shared memory, joining the ROS 2 graph, cycles, services,
actions, parameters, TF and recordings, step by step.

---

## 👥 Project Maintainers

| Name | Organization | GitHub | Role |
|------|--------------|--------|------|
| Francisco Martín Rico | Universidad Rey Juan Carlos | [fmrico](https://github.com/fmrico) | Project Lead |
