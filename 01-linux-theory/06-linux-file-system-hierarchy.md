# 6. Linux File System Hierarchy (FHS)

## 1. What is the Linux File System?

The Linux file system is a hierarchical structure used to organize and store files and directories.

In Linux, everything starts from a single main directory called the **Root Directory (`/`)**.

Unlike Windows, which uses separate drive letters such as C:, D:, and E:, Linux organizes files and devices under one directory tree.

## 2. Linux Directory Structure

The following diagram shows the major directories in Linux.

![Linux File System Hierarchy](../images/linux-file-system-hierarchy.png)

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── tmp
├── usr
└── var
```

## 3. Important Linux Directories

### 1. `/` – Root Directory

- The main directory of the entire Linux file system.
- All files and directories are located under `/`.
- Every Linux system starts its directory structure from root.

Example:
```bash
cd /
ls
```

### 2. `/home` – User Home Directories

- Stores personal directories of normal users.
- Each user generally has their own directory.
- Users store documents, downloads and personal files here.

Example:
```bash
cd /home
ls
```

### 3. `/root` – Root User's Home Directory

- Home directory of the root (administrator) user.
- It is different from the `/` root directory.

### 4. `/etc` – Configuration Files

- Stores system-wide configuration files.
- Used to configure services and applications.

Examples:
```bash
/etc/hostname
/etc/hosts
/etc/passwd
```

### 5. `/bin` – Essential User Commands

- Contains essential commands used by users and scripts.
- Examples include `ls`, `cp`, `mv` and `cat`.
- On many modern distributions, `/bin` is a symbolic link to `/usr/bin`.

### 6. `/sbin` – System Administration Commands

- Contains system administration utilities.
- Traditionally used for commands required for system maintenance.
- On modern distributions, it may be linked to `/usr/sbin`.

### 7. `/var` – Variable Data

- Stores data that changes frequently.
- Includes logs, caches, mail and application data.

Important directory:
```bash
/var/log
```

Example:
```bash
ls /var/log
```

### 8. `/tmp` – Temporary Files

- Stores temporary files created by applications and users.
- Files may be deleted automatically during reboot or by system cleanup.

Example:
```bash
cd /tmp
```

### 9. `/boot` – Boot Files

- Contains files required to start the Linux operating system.
- Includes the Linux kernel and bootloader-related files.

### 10. `/dev` – Device Files

- Contains special files representing hardware and virtual devices.
- Linux represents many devices as files.

Examples:
```bash
/dev/sda
/dev/null
/dev/tty
```

### 11. `/proc` – Process Information

- A virtual file system that provides information about running processes and the kernel.
- Its contents are generated dynamically by the kernel.

Example:
```bash
ls /proc
```

### 12. `/sys` – System Information

- Provides information about hardware devices, drivers and kernel components.
- Used by the kernel to expose device and system information.

### 13. `/usr` – User Applications and Utilities

- Contains many user applications, libraries and system utilities.
- Common directories include:

```text
/usr/bin
/usr/sbin
/usr/lib
/usr/share
```

### 14. `/lib` – Essential Libraries

- Contains essential shared libraries and kernel modules needed by system programs.
- On modern distributions, `/lib` may be linked to `/usr/lib`.

### 15. `/mnt` – Mount Directory

- Used as a temporary mount point for file systems.
- Administrators can mount external storage or partitions here.

### 16. `/media` – Removable Media

- Commonly used for automatically mounted removable devices.
- Examples include USB drives and external storage.

### 17. `/opt` – Optional Software

- Used for additional or third-party software packages.
- Some applications install their files under this directory.

### 18. `/run` – Runtime Data

- Stores temporary runtime information created after system startup.
- Contains information about running services and processes.

## 4. Absolute Path vs Relative Path

### Absolute Path

An absolute path specifies the complete location of a file or directory starting from `/`.

Example:
```bash
/home/sufiyan/Documents/file.txt
```

### Relative Path

A relative path specifies a location based on the current working directory.

Example:

If the current directory is `/home/sufiyan`, then:

```bash
cd Documents
```

This takes you to `/home/sufiyan/Documents`.

## 5. Important Commands to Explore the File System

| Command | Purpose |
|---|---|
| `pwd` | Displays the current directory |
| `ls` | Lists files and directories |
| `ls -l` | Displays detailed information |
| `cd /` | Moves to the root directory |
| `cd ..` | Moves to the parent directory |
| `mkdir` | Creates a directory |
| `touch` | Creates an empty file |
| `tree` | Displays directories in tree format |
| `find` | Searches for files and directories |

## 6. Practical Examples

**Example 1: Navigate to the root directory**

```bash
cd /
pwd
```

Output:
```text
/
```

**Example 2: Explore the `/etc` directory**

```bash
cd /etc
ls
```

**Example 3: Navigate to your home directory**

```bash
cd ~
pwd
```

**Example 4: Check system log files**

```bash
ls /var/log
```

## 7. Why is the Linux File System Important for DevOps?

Understanding the Linux file system is important because DevOps engineers regularly work with:

- Configuration files in `/etc`.
- Application logs in `/var/log`.
- User and application files in `/home` and `/opt`.
- System processes through `/proc`.
- Storage mounting through `/mnt`.
- Application binaries and utilities in `/usr`.

For example, when troubleshooting an application running on an AWS EC2 Linux server, an engineer may check `/var/log` to identify errors.
