<p align="center"><img src="https://raw.githubusercontent.com/DicerVM/.github/refs/heads/main/profile/dicervm-mark.svg" alt="DicerVM" width="96"></p>

# DicerVM

DicerVM is an open-source microVM manager for Linux, written in Rust. It runs Firecracker VMs with root disks from container images on containerd's devmapper snapshotter, and serves a REST API that the SlicerVM Go and TypeScript SDKs work with unchanged. It also includes an egress proxy that keeps credentials on the host, and launchers that run coding agents in a VM.

Documentation is at [dicervm.github.io](https://dicervm.github.io).

## Repositories

- [dicervm](https://github.com/DicerVM/dicervm): the daemon, the `dicer` CLI, the guest agent and the guest images.
- [dicervm.github.io](https://github.com/DicerVM/dicervm.github.io): the website and documentation.
- [agent-skills](https://github.com/DicerVM/agent-skills): Agent Skills that teach coding agents to use DicerVM.
- [slicer-sdk-go](https://github.com/DicerVM/slicer-sdk-go) and [slicer-sdk-ts](https://github.com/DicerVM/slicer-sdk-ts): mirrors of the SlicerVM SDKs, used for compatibility tests.

DicerVM is not affiliated with or endorsed by OpenFaaS Ltd. "Slicer" and "SlicerVM" are trademarks of OpenFaaS Ltd.
