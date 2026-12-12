
# File System

## 1. What is a File System?

A file system is a method used by an operating system to organize, store, retrieve, and manage files on storage devices.

## 2. Functions of a File System

- File creation and deletion
- Directory management
- File permissions
- Storage allocation
- Metadata management
- File access control

## 3. Common File Systems

| File System | Common Usage |
|---|---|
| NTFS | Windows |
| FAT32 | Removable storage |
| exFAT | USB drives and SD cards |
| ext4 | Linux |
| XFS | Linux servers |
| APFS | Apple devices |

## 4. Important File System Concepts

### File
A collection of stored information.

### Directory
Organizes files and other directories.

### Metadata
Information about a file, such as size, permissions, and timestamps.

### Inode
A data structure in Unix-like file systems that stores file metadata and references to data blocks.

### Partition
A logical division of a storage device.

## 5. File Permissions in Linux

Linux permissions include:

- Read (r)
- Write (w)
- Execute (x)

Example:

chmod 755 script.sh

This gives the owner read, write, and execute permissions, while group and others receive read and execute permissions.

## 6. Useful Linux Commands

pwd
ls -l
mkdir
touch
cp
mv
rm
cat
chmod
chown

## 7. Interview Questions

1. What is a file system?
2. What is NTFS?
3. Difference between NTFS and FAT32?
4. What is an inode?
5. What are file permissions?
6. What does chmod do?
7. What is a partition?

## Key Takeaway

File systems organize data and control how users and applications access stored information.
