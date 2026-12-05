# Whonix Libvirt XML Files for KVM and QEMU #

Libvirt XML files for Whonix-Gateway, Whonix-Workstation,
Whonix-Custom-Workstation and Whonix's internal network.

Whonix-Host grub branding, motd and issue banner.

Whonix-Host boot popup.

Shared folder: creates `/mnt/shared` on the host (owned by `user`) and attaches a
per-vm subtree `/mnt/shared/<vm-name>` to each of the Whonix-Gateway,
Whonix-Workstation and Kicksecure domains over qemu:///session, so each guest is
isolated from the others. Inside the share each guest account gets its own
isolated `0700` subdir (`/mnt/shared/user`, `/mnt/shared/sysmaint`) -- no shared
group, no cross-account read. The transport is 9p with `accessmode=mapped` by
default, which forces every guest-created host inode to mode 0640 (the guest
cannot create suid/executable files on the host) and supports both accounts. Set
`LIBVIRT_DIST_SHARED_TRANSPORT=virtiofs` to attach virtiofs instead (faster and it
preserves host ownership/mode, but passthrough: under qemu:///session only the
`user` account reaches its subdir, and the guest can create suid/executable files
on the host).

See also:
- https://www.kicksecure.com/wiki/KVM
- https://www.kicksecure.com/wiki/QEMU

## How to install `libvirt-dist` using apt-get ##

1\. Download the APT Signing Key.

```
wget https://www.kicksecure.com/keys/derivative.asc
```

Users can [check the Signing Key](https://www.kicksecure.com/wiki/Signing_Key) for better security.

2\. Add the APT Signing Key.

```
sudo cp ~/derivative.asc /usr/share/keyrings/derivative.asc
```

3\. Add the derivative repository.

```
echo "deb [signed-by=/usr/share/keyrings/derivative.asc] https://deb.kicksecure.com trixie main contrib non-free" | sudo tee /etc/apt/sources.list.d/derivative.list
```

4\. Update your package lists.

```
sudo apt-get update
```

5\. Install `libvirt-dist`.

```
sudo apt-get install libvirt-dist
```

## How to Build deb Package from Source Code ##

Can be build using standard Debian package build tools such as:

```
dpkg-buildpackage -b
```

See instructions.

NOTE: Replace `generic-package` with the actual name of this package `libvirt-dist`.

* **A)** [easy](https://www.kicksecure.com/wiki/Dev/Build_Documentation/generic-package/easy), _OR_
* **B)** [including verifying software signatures](https://www.kicksecure.com/wiki/Dev/Build_Documentation/generic-package)

## Contact ##

* [Free Forum Support](https://forums.kicksecure.com)
* [Premium Support](https://www.kicksecure.com/wiki/Premium_Support)

## Donate ##

`libvirt-dist` requires [donations](https://www.kicksecure.com/wiki/Donate) to stay alive!
