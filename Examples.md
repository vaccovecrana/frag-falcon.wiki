## Base installation on Alpine Linux (bare metal)

```sh
# /bin/sh

# System config

apk add gcompat curl bridge

echo 'SYSLOGD_OPTS="-C32768"' > /etc/conf.d/syslog

rc-update add syslog boot
rc-update add syslog
rc-service syslog start

cat <<'EOF' > /etc/modules
af_packet
ipv6
tun
kvm
kvm_intel
EOF

cat <<'EOF' > /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth1
iface eth1 inet dhcp

auto br0
iface br0 inet dhcp
    bridge_ports eth0
    bridge_stp off
    bridge_waitport 0
    bridge_fd 0
EOF

# Package installation

cd /usr/local/bin
curl -LO https://github.com/vaccovecrana/frag-falcon/releases/download/0.5.3/flc-linux-amd64
curl -LO https://github.com/firecracker-microvm/firecracker/releases/download/v1.8.0/firecracker-v1.8.0-x86_64.tgz

chmod +x /usr/local/bin/flc-linux-amd64
mv /usr/local/bin/flc-linux-amd64 /usr/local/bin/flc

tar -xvf firecracker-v1.8.0-x86_64.tgz
mv ./release-v1.8.0-x86_64/firecracker-v1.8.0-x86_64 /usr/local/bin/firecracker
rm -rfv firecracker-v1.8.0-x86_64.tgz release-v1.8.0-x86_64

# System service

cat <<'EOF' > /etc/init.d/frag-falcon
#!/sbin/openrc-run

name=$RC_SVCNAME
command="/usr/local/bin/flc"
command_args="--api-host=0.0.0.0 --api-port=8080 --vm-dir=/ff/virtual-machines --krn-dir=/ff/kernels --fc-path=/usr/local/bin/firecracker"
description="Frag-falcon VMM service"

depend() {
  need net
}

start() {
  ebegin "Starting $name"
  start-stop-daemon --start --background \
    --exec /bin/sh -- -c "$command $command_args 2>&1 | logger -t $RC_SVCNAME"
  eend $?
}

stop() {
  ebegin "Stopping $name"
  pkill -f "/usr/local/bin/flc --api-host=0.0.0.0 --api-port=8080 --vm-dir=/ff/virtual-machines --krn-dir=/ff/kernels --fc-path=/usr/local/bin/firecracker"
  eend $?
}
EOF

mkdir -p /ff/virtual-machines
mkdir -p /ff/kernels

curl -L https://github.com/vaccovecrana/frag-falcon/raw/main/ff-test/src/test/resources/kernel/vmlinux-6.1.98 > /ff/kernels/vmlinux-6.1.98

chmod +x /etc/init.d/frag-falcon
rc-update add frag-falcon default

echo 'reboot and check: /etc/init.d/frag-falcon status'
```