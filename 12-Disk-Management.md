
# Disk Management

## 1. What is Disk Management?

Disk management involves organizing, monitoring, formatting, and maintaining storage devices.

## 2. Types of Storage Devices

### HDD
- Uses magnetic disks.
- Contains moving mechanical parts.
- Generally offers lower cost per GB.

### SSD
- Uses flash memory.
- Has no moving mechanical parts.
- Generally provides faster access than HDDs.

## 3. Important Disk Management Concepts

### Partitioning
Dividing a storage device into logical sections.

### Formatting
Preparing a partition with a file system.

### Mounting
Making a file system accessible through a directory.

### Disk Cleanup
Removing unnecessary files to free storage space.

### Disk Monitoring
Checking available space and storage health.

## 4. MBR vs GPT

| MBR | GPT |
|---|---|
| Older partitioning scheme | Modern partitioning scheme |
| Commonly limited to 4 primary partitions | Supports many partitions |
| Limited disk size support | Supports very large disks |
| Common with legacy BIOS | Common with UEFI |

## 5. Useful Linux Commands

lsblk
df -h
du -sh
blkid
mount
umount

## 6. Useful Windows Commands

diskmgmt.msc
chkdsk
diskpart
Get-Disk
Get-Volume

## 7. Interview Questions

1. What is disk management?
2. Difference between HDD and SSD?
3. What is partitioning?
4. What is formatting?
5. What is mounting?
6. Difference between MBR and GPT?
7. How do you check available disk space?

## Key Takeaway

Disk management helps maintain storage organization, availability, and reliability.
