# Talos machine config

Secret-free source for the homelabs-k8 Talos configs. Full configs are generated
locally from these files plus `secrets.yaml`, which is never committed.

Versions: talosctl v1.14.2, Kubernetes v1.37.1

## Layout

- `patches/common.yaml` - all nodes (installer image with Image Factory extensions, install disk wipe)
- `patches/controlplane.yaml` - control planes (install disk, API VIP 192.168.1.10)
- `nodes/*.yaml` - per node (hostname; workers also install disk)
- `schematic.yaml` - the Image Factory schematic (extension list) behind the installer image.
  Its ID is `348c0beb41fee9b42ba171a299b7d0d53cef5b2513841c23ed72e21bc1959d96`.
  Do NOT use `376567988ad3...`: that is the empty "vanilla" schematic with no extensions.

## Rebuild a node's config

Generate the base configs (control plane and worker):

```
talosctl gen config homelabs-k8 https://192.168.1.10:6443 --with-secrets <path-to>/secrets.yaml --kubernetes-version 1.37.1 --config-patch "@patches/common.yaml" --config-patch-control-plane "@patches/controlplane.yaml" --output-dir generated
```

Add the node-specific patch (example: cp1):

```
talosctl machineconfig patch generated/controlplane.yaml --patch "@nodes/cp1.yaml" -o generated/cp1.yaml
```

Check before applying (shows differences, changes nothing):

```
talosctl -n <node-ip> apply-config --file generated/cp1.yaml --dry-run
```
