1. Install the packages: `apt install wireguard-tools wireguard-dkms nfs-common`
2. curl -sfL https://get.k3s.io | K3S_URL=https://ip:6443 K3S_TOKEN=TOKEN sh -
3. add `--node-external-ip` to k3s systemd config