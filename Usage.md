The following notes expand on the steps defined in the [Quick Start](https://github.com/vaccovecrana/frag-falcon?tab=readme-ov-file#quick-start) section of this repository.

In order to create and manage micro VMs, `flc` extends the Firecracker [configuration format](https://github.com/firecracker-microvm/firecracker/blob/main/src/firecracker/swagger/firecracker.yaml).

The JSON/Yaml shape of configuration data that `flc` can manage looks roughly like this:

> API requests use JSON, but the UI editor allows you to use YAML as an input format.

```yaml
vm:
  tag:
    label: ssh-box-00
    description: New VM description
  image:
    source: dcr-int.vacco.io/busybox-ssh:1
    rootDir: /media/md0/virtual-machines/4e0a/initramfs.cpio
    entryPoint: ["/usr/sbin/sshd", "-D"]
    env:
      - key: PATH
        val: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
  config:
    bootsource:
      kernel_image_path: /media/md0/kernels/vmlinux-6.1.98
    machineconfig:
      mem_size_mib: 512
      vcpu_count: 1
    networkinterfaces:
      - guest_mac: 82:5c:ef:c1:30:f4
        host_dev_name: tap4e0a.0
        iface_id: eth0
network:
  brIf: br30
  dhcp: true
rebuildInitRamFs: false
```

In this structure all attributes are defined, validated and managed by `flc`, with the exception of `[vm.config]` (and anything underneath) where only minimal validations and restrictions are applied. This is because the `[vm.config]` section is passed directly to `firecracker` at runtime, which gives you the freedom to customize the micro VM with any configuration options allowed by `firecracker` itself.

See the the [definitions](https://github.com/firecracker-microvm/firecracker/blob/39a0fae6b2ab04ab4754ca89b38a2ead23441bd0/src/firecracker/swagger/firecracker.yaml#L704) section of the Firecracker Swagger docs to find which Firecracker configuration attributes are available. In particular, I would recommend reviewing:

- `BootSource`
- `Drive`
- `FullVmConfiguration`
- `MachineConfiguration`
- `NetworkInterface`
- `Vsock`

For `flc`, the most important attributes are:

- `[vm]` - the Vm configuration root.
- `[network]` - the Linux network bridge configuration options for this VM.
- `[rebuildInitRamFs]` - this allows you to upgrade/downgrade the base Docker image that the MicroVM will run.

This example contains a full configuration template for the [uptime-kuma](https://hub.docker.com/r/louislam/uptime-kuma) Docker image as a micro VM:

```yaml
vm:
  tag:
    id: 1aaa
    label: uptime-kuma-00
    description: Uptime Kuma
  image:
    source: docker.io/louislam/uptime-kuma:latest
    rootDir: /media/md0/virtual-machines/2aa0/initramfs.cpio
    workingDir: /app
    entryPoint:
      - /usr/bin/dumb-init
      - --
      - extra/entrypoint.sh
    cmd:
      - node
      - server/server.js
    env:
      - key: PATH
        val: /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
      - key: NODE_VERSION
        val: 18.20.2
      - key: YARN_VERSION
        val: 1.22.19
      - key: UPTIME_KUMA_IS_CONTAINER
        val: "1"
    envUsr:
      - key: FF_MOUNT_0
        val: /dev/vda:/app/data:true:false
  config:
    bootsource:
      kernel_image_path: /media/md0/kernels/vmlinux-6.1.98
    drives:
      - drive_id: data
        is_read_only: false
        is_root_device: false
        path_on_host: /media/md0/virtual-machines/2aa0/uptime-kuma.img
    machineconfig:
      mem_size_mib: 2048
      vcpu_count: 1
    networkinterfaces:
      - guest_mac: AC:8E:FF:AA:E8:B4
        host_dev_name: tap2aa0.0
        iface_id: eth0
network:
  brIf: br30
  dhcp: true
rebuildInitRamFs: false
```

- Explain Linux bridge networking setup (both static/DHCP based) and FF runtime environment variables for network configuration.
- Explain how common VM tasks:
  - Configure Docker image.
  - Configure CPU/RAM.
  - Configure drives (and the FF runtime environment variables needed to map disk images to VM rootfs paths).