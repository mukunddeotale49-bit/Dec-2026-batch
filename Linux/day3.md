

# Linux Directory Structure

## Users

| User        | Home Directory   |
|-------------|------------------|
| root        | `/root`          |
| normal user | `/home/username` |

## Root Directory Tree

```
Root dir
/
│
├──► bin ─────────► binary (everyday use commands)
│
├──► boot ────────► boot ────────► grub boot loader (grub.conf)
│
├──► dev ─────────► system devices
│
├──► etc ─────────► Conf (user/system/program)
│
├──► home ────────► dir for normal user
│
├──► lib ─────────► library (C programming library)
│
├──► lib64 ───────► library (C programming library)
│
├──► mnt ─────────► default dir for mounting devices
│
├──► media ───────► media files / cdrom
│
├──► opt ─────────► optional package data
│
├──► proc ────────► running program related data
│
├──► run ─────────► system daemon program
│
├──► root ────────► root user home dir
│
├──► sys ─────────► system files
│
├──► sbin ────────► system binary
│
├──► tmp ─────────► temporary
│
├──► usr ─────────► bin, sbin, lib, lib64 ────────► system user binary
│
└──► var ─────────► variable files
```

## Compact Tree View

```
/                      (Root dir)
├── bin/               binary (everyday use commands)
├── boot/              boot
│   └── grub           grub boot loader (grub.conf)
├── dev/               system devices
├── etc/               Conf (user/system/program)
├── home/              dir for normal user
├── lib/               library (C programming library)
├── lib64/             library (C programming library)
├── mnt/               default dir for mounting devices
├── media/             media files / cdrom
├── opt/               optional package data
├── proc/              running program related data
├── run/               system daemon program
├── root/              root user home dir
├── sys/               system files
├── sbin/              system binary
├── tmp/               temporary
├── usr/               system user binary
│   ├── bin
│   ├── sbin
│   ├── lib
│   └── lib64
└── var/               variable files
```

## Directory Reference

| Directory | Purpose                                   |
|-----------|-------------------------------------------|
| `/bin`    | Binary (everyday use commands)            |
| `/boot`   | Boot files; GRUB boot loader (`grub.conf`)|
| `/dev`    | System devices                            |
| `/etc`    | Configuration (user/system/program)       |
| `/home`   | Directories for normal users              |
| `/lib`    | Library (C programming library)           |
| `/lib64`  | Library (C programming library)           |
| `/mnt`    | Default directory for mounting devices    |
| `/media`  | Media files / cdrom                       |
| `/opt`    | Optional package data                     |
| `/proc`   | Running program related data              |
| `/run`    | System daemon programs                    |
| `/root`   | Root user home directory                  |
| `/sys`    | System files                              |
| `/sbin`   | System binary                             |
| `/tmp`    | Temporary files                           |
| `/usr`    | System user binary (`bin`, `sbin`, `lib`, `lib64`) |
| `/var`    | Variable files                            |

## Notes

- On most systems the GRUB config is at `/boot/grub/grub.cfg` (or `/boot/grub2/grub.cfg`). `grub.conf` is the older GRUB Legacy name.
- On many modern distros, `/bin`, `/sbin`, `/lib` and `/lib64` are symlinks into `/usr`.
- Linux directory names are case-sensitive, so use `opt` and `lib64`, not `Opt` and `Lib64`.
