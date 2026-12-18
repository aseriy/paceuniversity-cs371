# Debug

You are using iPXE to boot Ubuntu 24.04.5 Server via autoinstall (nocloud-net). This setup works cleanly inside a Dockerized QEMU test harness, and you can reuse your exact iPXE script and user-data / meta-data seed files with only a minor adjustment for serial console logging.

## Project Structure

Organize your local test workspace so your HTTP/TFTP server mounts your actual files directly:

```
pxe-test/
├── docker-compose.yml
├── dnsmasq.conf
├── boot.ipxe          # Your iPXE script
└── www/
    ├── ubuntu/        # Holds ubuntu-24.04.5-live-server-amd64.iso & netboot/amd64/{linux,initrd}
    └── seed/          # Holds user-data and meta-data
```


## `docker-compose.yml`

This sets up an isolated 10.99.0.0/24 bridge network so DHCP never leaks onto your real LAN, pairs dnsmasq + nginx to serve your boot files, and launches a QEMU VM with KVM acceleration.

```yaml
services:
  pxe-server:
    image: alpine:latest
    container_name: pxe-server
    cap_add:
      - NET_ADMIN
    volumes:
      - ./dnsmasq.conf:/etc/dnsmasq.conf:ro
      - ./boot.ipxe:/srv/tftp/boot.ipxe:ro
      - ./www:/srv/www:ro
    networks:
      pxe_net:
        ipv4_address: 10.99.0.2
    command: >
      sh -c "apk add --no-cache dnsmasq darkhttpd &&
             darkhttpd /srv/www --port 80 --daemon &&
             dnsmasq -k --log-dhcp"

  pxe-client:
    image: alpine:latest
    container_name: pxe-client
    depends_on:
      - pxe-server
    devices:
      - /dev/kvm:/dev/kvm
    stdin_open: true
    tty: true
    networks:
      pxe_net:
        ipv4_address: 10.99.0.10
    command: >
      sh -c "apk add --no-cache qemu-system-x86_64 qemu-img &&
             qemu-img create -f qcow2 /tmp/disk.qcow2 20G &&
             qemu-system-x86_64
               -enable-kvm
               -m 4096
               -smp 2
               -nographic
               -boot n
               -drive file=/tmp/disk.qcow2,if=virtio,format=qcow2
               -netdev user,id=net0,tftp=/dev/null
               -device virtio-net-pci,netdev=net1
               -netdev tap,id=net1,ifname=tap0,script=no,downscript=no"
```

Note on networking: Because QEMU needs to pass raw DHCP broadcasts directly to dnsmasq on the Docker bridge, it is cleanest to bridge eth0 and tap0 inside pxe-client. Replace the pxe-client command above with this self-contained bridge script:

```yaml
    cap_add:
      - NET_ADMIN
    command: >
      sh -c "apk add --no-cache qemu-system-x86_64 qemu-img iproute2 &&
             ip link add br0 type bridge &&
             ip link set eth0 master br0 &&
             ip tuntap add dev tap0 mode tap &&
             ip link set tap0 master br0 &&
             ip link set up dev br0 &&
             ip link set up dev tap0 &&
             qemu-img create -f qcow2 /tmp/disk.qcow2 20G &&
             qemu-system-x86_64
               -enable-kvm -m 4096 -smp 2 -nographic -boot n
               -drive file=/tmp/disk.qcow2,if=virtio,format=qcow2
               -netdev tap,id=net0,ifname=tap0,script=no,downscript=no
               -device virtio-net-pci,netdev=net0"

networks:
  pxe_net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.99.0.0/24
```

## `dnsmasq.conf`

This handles the PXE chainload to iPXE (QEMU's built-in PXE ROM is already iPXE, so it immediately fetches `boot.ipxe` over TFTP):

```ini
interface=eth0
bind-interfaces
dhcp-range=10.99.0.50,10.99.0.150,12h
dhcp-option=3,10.99.0.1
dhcp-option=6,8.8.8.8

enable-tftp
tftp-root=/srv/tftp

# If request comes from iPXE, hand it the script; otherwise chainload iPXE
dhcp-match=set:ipxe,175
dhcp-boot=tag:ipxe,boot.ipxe
dhcp-boot=undionly.kpxe
```

## Tweaking Your iPXE Script for Fast Debugging

Add `console=ttyS0` to your kernel line so the entire Ubuntu Subiquity/Cloud-Init boot log prints directly to your terminal when you run `docker compose run --rm pxe-client`:

```ipxe
#!ipxe
set ubuntu http://10.99.0
set seed http://10.99.0

kernel ${ubuntu}/netboot/amd64/linux initrd=initrd \
  root=/dev/ram0 ramdisk_size=1500000 \
  cloud-config-url=/dev/null ip=dhcp \
  url=${ubuntu}/ubuntu-24.04.5-live-server-amd64.iso \
  autoinstall ds=nocloud-net;s=${seed} \
  console=ttyS0

initrd ${ubuntu}/netboot/amd64/initrd
boot
```


## Tips for Iterating Quickly

- Run interactively: Start the server in the background with docker compose up -d pxe-server, then run docker compose run --rm pxe-client whenever you want to test an install. When you press Ctrl+A then X, QEMU exits and --rm automatically destroys the container and virtual disk.
- Watch out for storage: layout in user-data: Bare metal often uses /dev/nvme0n1 or /dev/sda, while QEMU with if=virtio exposes /dev/vda. In your user-data, avoid hardcoding path: /dev/nvme0n1; use match: { size: largest } instead so the exact same user-data works on both QEMU and bare metal.
- Inspect failed installs without rebooting: If Subiquity hits an error in the terminal, press Alt+F2 (or switch to a shell via the Subiquity TUI menu) and check /var/log/installer/autoinstall-user-data and /var/log/cloud-init-output.log.
