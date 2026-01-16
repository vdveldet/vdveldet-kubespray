# Ansible Role: kubernetes_apps

Role kubernetes_apps (auto-fixed for Galaxy import)

## Description

This role is part of the [Kubespray](https://github.com/kubernetes-sigs/kubespray) project,
which provides Ansible playbooks to deploy a production-ready Kubernetes cluster.


## Sub-roles

This parent role contains the following sub-roles:

- `ansible`
- `argocd`
- `cluster_roles`
- `common_crds`
- `container_engine_accelerator`
- `container_runtimes`
- `csi_driver`
- `external_cloud_controller`
- `external_provisioner`
- `helm`
- `ingress_controller`
- `kubelet_csr_approver`
- `metallb`
- `metrics_server`
- `node_feature_discovery`
- `persistent_volumes`
- `policy_controller`
- `registry`
- `scheduler_plugins`
- `snapshots`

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
