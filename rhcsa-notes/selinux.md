## Working Modes

If SELinux is enabled and there are no other configurations, then all system calls are denied. In order to choose what is allowed, we use a policy. Policies define which source domain is allowed access to which target domain.

### Source Domain

This is the object that is attempting to access something. This is generally a user or a process.

### Target Domain

This is the object being accessed. This is either a file, a directory, or a network port.

---

To define what is allowed, **context** labels are used, which are used to define access rules.

| Element | Usage |
| --- | --- |
| Policy | A set of rules that define which source has access to which target. |
| Source Domain | The object that is attempting to access a target. |
| Target Domain | The thing that the source domain wants to access. |
| Context | A security label that is used to categorise objects. |
| Rule | A part of the policy that determines which source domain has what permissions to which target domain. |
| Label | A context label; determines which source domain has access to which target domain. |


If SELinux is enabled on a system, there are two modes that one can use:

- **Enforcing**
- **Permissive**

Enforcing mode means that SELinux is operational and enforcing all the rules in the policy. Permissive mode, on the other hand, no access is blocked, but logging continues. Permissive mode is good for troubleshooting but does make the system insecure. Check out the current policy with the following command:

`cat /etc/sysconfig/selinux`

In order to change the mode of SELinux, it must be set with GRUB. To disable it, use the GRUB kernal boot argument `selinux=0`. Setting `enforcing=0` as a boot argument will also turn on permissive mode.

The `getenforce` command is used to see whether enforcing mode or permissive mode is enabled. The command `setenforce 0` will temporarily put SELinux into permissive mode. Using `setenforce 1` will put SELinux in enforcing mode temporarily. `sestatus` used with `-v` shows information about the current status of SELinux.

## Context Settings & Policy

The context is a label that can be applied to:

- Files and directories
- Ports
- Processes
- Users

### Monitoring Context Labels

Using the `-Z` argument in many commands provides further information about context settings. One example is `ls -1Z`, but make sure to run this command with elevated priviliges.

All context labels consists of three different parts:

- **User**: Recognised by `_u` in the context label. On most directories, it's set to `system_u`.
- **Role**: The role is recognised by `_r` in the context label. Most objects are labelled with the `object_r` role.
- **Type**: 
