# The Network File System

Network file system is an internet standard protocol that allows operating systems/computers on the internet or local network to use a remote computer's file system as it's own; this is either through TCP or UDP, depending on NFS version. NFS supports native linux file permissions and file system attributes. 

NFS has both a server and a client. Servers export directories while clients mount these diirectories as local.

Mounting can be manual, persistent or automatic. 

Manual mounting occurs when a client mounts the exported directory using the mount command *This mount does not persist after a reboot*. To mount an export persistently, we use the `etc/fstab` file and add a new entry, to mount the exports automatically, we make use of automount's autofs service.

#### Finding exported directories on a host

To find out which directories a server exports/exposes. you use the `showmount -e servername`.

#### Mounting exported directories

To mount exposed directories, we use the `mount` option with the  -t flag, the flag is optional as the command will autodetect if it's a NFS mount because of the *server:/export mountpoint* . After mounting, you can browse the file system normally.

#### Persistently mounting an export

To peristently mount an export, you'll need to add an entry in the `/etc/fstab` file.
below is an example

```bash 
server:/exported_dir /mnt/exports nfs rw,sync 0 0 

```

#### Unmounting an export

To unmount, you simply use the `umount *mountpoint*` command. To unmount a permanent mount, you first unmount the mountpoint, then delete the entry from the `/etc/fstab` file.



### Automatic Mounting 

Automatic mounting happens throught the autofs service. Mounting NFS exports comes with advantages like; it does not require the intervention of a root user, it automatically unmounts the export when not in use after timeout, saving resources and avoiding file system corruption. Automounting also mount an export on-demand.

There are two ways to achieve automounting;
- Direct mounts
- Indirect mounts

Both are configured using special files known as the Master file and the Map file. The master file is used to map a mount point to a map file. This file can be found in the `/etc/` dir as `auto.master`, though to confugure your own, it is recommended to create your custom drop in file in the `/etc/auto.master.d/` directory. Master files can have any name but must end in the `.autofs` extension 

A map file has the following name format `/etc/auto.*name*`, where name represents the content of the file. The automounter, using the map file creates directories if they do not exist before it starts, if the directory already exists, the automounter does not remove or recreate them. If a timeout is specified, the directory is automatically unmounted.  

#### Direct mounts

In direct mounts, the mount point is fixed, the file system mounts is unchanging,  and a direct mount exists as a permanent directory.
 To create a direct mount file, you use the following format on the master file. A direct mount point exists exists as a permanent directory.
```bash
*Mountpoint* *map-file*
/-        /etc/auto.direct

```

A direct map file configures the properties of individual on demand mount points. It specifies an absolute path to the mount point.
Below is an example of a mapfile configuration.

```bash
*mountpoint* *options*  *source_export*
/mnt/docs      -rw,sync  host:/share/docs

```

The mount point options start with (-) and are comma separated with no spaces

#### Indirect mounts

In indirect mounts, a mount point location is unknown until the mount demand occurs. Although indirect mount point appear exists, the autofs service creates them when the mount demand occurs, and deletes them when the demand ended and the file system is unmounted.

To create an indirect mount, the master file will be as follows.

```bash
*mount point*       *mapfile*
/shares             /etc/auto.indirect 

```
In this setting, the `/shares` directory will be the base mount point for the indirect mount. the `/etc/auto.indirect` mapfile contains the mount details.
The map file will have the following details

```bash
*mount point*       *mount-options*     *source*
work                -rw,sync            hosta:/shares/work

```
##### Wildcards in MapFiles

When the NFS server exports multiple subdirectories, the automounter can be configured to access the subdirectories with a single mapping entry. For that, in the map file, on the mount option you specify the (\*) wildcard character and specify an ampersand(&) in the source location. The map file will look like this

```bash 

*mountpoint*    *options*   *source*
*               -rw,sync    hosta:/shares/&
```

So if a user tries to access `/shares/work` the wildcard would automatically resolve to `/shares/work` 
