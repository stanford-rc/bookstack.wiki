Welcome to the bookstack wiki!

# Instances

## On-prem Prod

The production instance is located on-prem, hosted on `srcc-containerhost-srcf`.  It's an LXC container.

The credentials are in Wallet `file password/its-rc/root/srcc-containerhost`.  SSH to `srcc-containerhost-srcf.stanford.edu`, either via VPN or bastion host.  Then, run `lxc shell rc-bookstack-srcf` to get a shell on the 'virtual machine'.