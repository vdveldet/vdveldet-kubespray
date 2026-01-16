# Ansible Role: container_engine

Role container_engine (auto-fixed for Galaxy import)

## Description

This role is part of the [Kubespray](https://github.com/kubernetes-sigs/kubespray) project,
which provides Ansible playbooks to deploy a production-ready Kubernetes cluster.


## Sub-roles

This parent role contains the following sub-roles:

- `containerd`
- `containerd_common`
- `cri_dockerd`
- `cri_o`
- `crictl`
- `crun`
- `docker`
- `gvisor`
- `kata_containers`
- `nerdctl`
- `runc`
- `skopeo`
- `validate_container_engine`
- `youki`

## Requirements

See the main [Kubespray documentation](https://kubespray.io/) for requirements.

## Role Variables

See `defaults/main.yml` and `vars/main.yml` for available variables.

## Dependencies

See `meta/main.yml` for role dependencies.

## Example Playbook

This role is typically used as part of the Kubespray cluster deployment.
See the [Kubespray documentation](https://kubespray.io/) for usage examples.

## License

Apache License 2.0

## Author Information

This role is maintained by the Kubespray community.
For more information, visit: https://github.com/kubernetes-sigs/kubespray
