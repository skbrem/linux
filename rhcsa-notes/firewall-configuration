## Linux Firewalling

A firewall is used to control the flow of traffic entering and exiting the server. The netfilter subsystem is built into the kernel and allows the kernel to inspect all of the packets that enter the server. It's able to act on the packet, either allowing it or denying it.

## Older Firewalls

For a long time, the default firewall on RHEL was iptables, which was controlled with the command-line tool `iptables`. `iptables` provided controls over firewall rules, but it's syntax made it difficult to work with.

Modern versions of RHEL now ship with `nftables` instead, which has supplanted `iptables`. The `nft` tool provides an interface for the admin to write rules to `nftables` directly. `Firewalld` was then added later to make it even easier to work with `nftables`.


