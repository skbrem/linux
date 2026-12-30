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

```bash
cat /etc/sysconfig/selinux
```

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
- **Type**: This is recognised by the `_t` within the context label.

## Setting Context Types

There are two commands that are needed when it comes to setting context types:

- `semanage`: This command will write new context to the SELinux policy. After which is then applied to the file system.
- `chcon`: Should normally be avoided where possible This writes new context to the file system but not to the policy.

The `semanage` command may not be installed by default. It's possible to use the `dnf whatprovides */semanage` to find the correct RPM package and then install it.

### `semanage`

In order to set context with `semanage`, the appropriate context is needed. One way to find context is by looking for the default context on items that already exist. An example would be use to `ls -Z /var/www` in order to view the context on a custom web webserver, DocumentRoot. Here, the context settings are set to `httpd_sys_content_t`. In order to set this context type for any new directory that you want to use as the DocumentRoot, you'd use the following command:

```bash
semanage fcontext -a -t httpd_sys_content_t "/dir(/.*)?"
```

Here, the option `-a` is used to add a context type, and it's what's needed for all directories that are manually created. Next, we use `-t` to change the context type. The end of the command is composed of a regular expression, which refers to the directory `dir` and anything that might exist within and below this directory.

Once the context has been set, the next task is to write it to the policy, and not to the file system. The following command will complete the process:

```bash
restorecon -R -v /dir
```

The new context is then applied, which allows the httpd process access to the directory.

## Finding The Right Context Type

The following approaches can be used to find the correct context type:

- Looking at the default environment.
- Reading the config files.
- Using `man -k _selinux in order to find SELinux man pages for a specific service.
- Using the messages that are written to the system logging service by `sealert`.

The easiest way to get more information about context is by looking at the default configuration. For instance, every package that's downloaded from Red Hat's repos will have their own default context which can be copied. 

The best source of information remains:

```bash
man -k _selinux
```

This will search the whole database for any man pages that match _selinux, providing a complete and comprehensive overview of all the pages that are related to SELinux. It's worth noting that these pages are not installed by default on RHEL 10, and will need to be installed.

## Restoring Default File Context

The `restorecon` is especially useful as it allows you to redefine the wrong context settings, where `restorecon` can reapply it from the policy to the file system.

This is how new context settings are applied:

- When a file is created, it inherits the context settings from the parent directory.
- When a file is copied to a directory, it's considered a new file, and thus inherits the context settings from the parent directory
- If a file is moved or copied while keeping its properties (`cp -a`), the original context settings of the file remain applied.

It's possible to relabel the whole file system, which will apply the context settings that are defined in the policy. There are two ways to relabel the file system:

1. Use the command `restorecon -Rv /`
2. Create a file with the name `/.autorelabel`.

If the `/.autorelabel` file exists, the next time the server restarts, the file system will be relabelled. The `/.autorelabel` file will then be removed automatically. This is a good idea when the admin isn't sure that the context labels are consistent with the policy.

Sometimes the system will relabel itself. If a server has been started in permissive mode for troubleshooting and modifications have been made, SELinux will usually pick up that some changes have been made. This will then prompt an automatic relabelling for the entire file system. On very large file systems, this process can take a long time. On smaller, basic systems, this should not take more than a few minutes.

## Port Access

If services are configured to listen on nondefault ports, the correct context will need to be applied to that port, otherwise the service will not have access.

The `semanage port` command is used to set a port label. For example, if an admin wanted their Apache web server to offer a service on port 8008, the command `semanage port -a -t httpd_port_t -p tcp 8008` would be used. The change will be effective immediately, and there will be no need to use the `restorecon` command.

## Modifying SELinux With Boolean Settings

SELinux Booleans make it easy to change the behaviour of a rule. It's possible to use a Boolean to change many rules at once, or to deny certain behaviours.

If a Boolean is used to deny specific activity, then this activity will always be denied on the system, no matter what changes are made in the configuration file. By the same token, activity that is allowed by SELinux will always be allowed by the system, even if it's denied in the configuration file.

It's possible to get a list of the Booleans on the system by using the `getsebool -a` commandSELinux Booleans make it easy to change the behaviour of a rule. It's possible to use a Boolean to change many rules at once, or to deny certain behaviours.

If a Boolean is used to deny specific activity, then this activity will always be denied on the system, no matter what changes are made in the configuration file. By the same token, activity that is allowed by SELinux will always be allowed by the system, even if it's denied in the configuration file.

It's possible to get a list of the Booleans on the system by using the `getsebool -a` command. Use `grep` to filter through the results. Another way to see the active Booleans is with the `semanage boolean -l` command, which does provide more detail on the Booleans being used.

Changing a Boolean is done with the `setsebool` command. For example, to turn on anonymous writes for`ftpd_anon_write`, we would use the following command: `setsebool ftpd_anon_write on`. The runtime values of the Boolean are changed immediately, but not permanently. To make it permanent, the `-P` flag is used, but this can take some time to process as the policy will need to recompiled.

## SELinux Policy Violations

SELinux creates a log of everything that it does on the system. The main source of the logging information can be found in the audit log, which is in `/var/log/audit/audit.log`. Messages from SELinux are logged with type=AVC. To see which messages are created by SELinux, use the command `grep AVC /var/log/audit/audit.log`.

We can analyse the log that we get from SELinux. For instance, we may see an `avc: denied { object }` message, and after that will be the process ID followed by the name of the service, for instance: `comm="httpd"`. The means that the httpd service attempted to access the `object` request was denied. We also see the path, which is where the httpd service tried to access. 

The last part of the log message includes information about the **source context** and the **target context**. In this example, the source context (`scontext`) is the context of httpd, and would be set to http_t. The target context (`tcontext`) is the context of the context of the file in the path is set to default_t. This means that there are two different types and SELinux does not want them to interact.

## Analysing SELinux

The `sealert` utility can help provide information about SELinux events. If wanting to make use of this service, it's a good idea to install it:

```bash
dnf -y install setroubleshoot-server
```

Once this is installed, it's a good idea to restart the service to ensure that all of the relevant services are functioning correctly. We can use the `journalctl | grep sealert` command to get more information about SELinux events. A command will be suggested in the output that we can run to get much more information about these events. In this case, the command is:

```bash
sealert -l 9605c86e-c05b-4427-a98f-1c6247ca079d
```

Not only does it provide information on an event, but it also includes commands and other info on how to fix the issue. This is a minor problem that's easy to fix, but sometimes there can be hundreds of context types are shown, and it's up to the admin to sort through them. It makes things a lot easier to ensure that the `setroubleshoot-server` package is installed, which provides much more detail about different SELinux-related events and issues.
