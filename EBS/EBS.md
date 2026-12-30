# Amazon EBS (Elastic Block Store) — Hands-on Notes & Workflows

Practical documentation and lab workflows covering **Amazon EBS (Elastic Block Store)**—identifying attached disks in Linux, provisioning and mounting volumes, cloning data across EC2 instances with snapshots, cross-Region disaster recovery copies, and resource cleanup.

---

## 1. Essential EC2 Disk & System Commands

Before working with EBS volumes, these Linux commands help inspect server identity and attached storage:

| Command | Purpose |
| :--- | :--- |
| **`sudo su -`** | Switch to the `root` user when full administrative access is needed. |
| **`hostnamectl set-hostname <name>`** | Permanently rename the EC2 instance (persists across reboots, e.g., `web-server-01`). |
| **`lsblk`** | **List Block Devices** — displays every disk and partition attached to the server along with its mount point (if any). |
| **`df -Th`** | Reports disk usage with **`-T`** (filesystem type such as `ext4` or `xfs`) and **`-h`** (human-readable sizes). |

### Sample Output

```bash
$ lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
nvme0n1     259:0    0    8G  0 disk
└─nvme0n1p1 259:1    0    8G  0 part /
nvme1n1     259:2    0   10G  0 disk

$ df -Th
Filesystem      Type  Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  xfs   8.0G  1.6G  6.5G  20% /
```

Notice `nvme1n1` appears in `lsblk` with **no mount point**—it is an attached raw disk that has not yet been formatted or mounted.

- **`lsblk`** confirms whether the OS detects the newly attached disk.
- **`df -Th`** confirms whether the disk is formatted, mounted, and ready for use.

---

## 2. What Is Amazon EBS?

**Amazon Elastic Block Store (EBS)** provides **block-level, persistent storage volumes** for EC2 instances—functioning like a virtual SSD or HDD attached to your server.

Unlike ephemeral instance store storage, data on an EBS volume **persists even when the EC2 instance is stopped and restarted**.

### Key Features
- **Persistent Storage**: Data survives instance stop/start cycles.
- **High Availability & Durability**: Automatically replicated within its Availability Zone (AZ), designed for **99.999% durability**.
- **Portable Within an AZ**: Can be detached from one EC2 instance and attached to another in the same AZ.
- **Elastic Resizing**: Increase volume size or change volume type online without detaching it.
- **Point-in-Time Snapshots**: Create incremental backups stored internally in Amazon S3.
- **Encryption at Rest**: Integrated with **AWS KMS** (Key Management Service).
- **Multi-Attach (`io2` Block Express)**: Supports attaching a single volume to multiple compatible EC2 instances simultaneously.
- **Local Snapshots**: Supported for point-in-time backups on AWS Outposts and Local Zones where applicable.

### EBS Volume Types

| Volume Type | Best Suited For |
| :--- | :--- |
| **General Purpose SSD (`gp3` / `gp2`)** | Most everyday workloads, boot volumes, and dev/test environments |
| **Provisioned IOPS SSD (`io1` / `io2`)** | Latency-sensitive, high-performance databases |
| **Throughput Optimized HDD (`st1`)** | Big data, data warehouses, and log processing |
| **Cold HDD (`sc1`)** | Infrequently accessed, throughput-oriented archival workloads |

### Typical EBS Workflow
1. Launch an EC2 instance.
2. Create and attach an EBS volume in the same Availability Zone.
3. Format the raw volume and mount it to a Linux directory.
4. Store application data, databases, logs, or container volumes on it.
5. Take snapshots regularly for backups, cloning, and disaster recovery.

### Common Use Cases
- Persistent application data and file systems
- Self-managed databases (MySQL, PostgreSQL, MongoDB)
- Centralized application logs
- Docker / container runtime storage
- Automated backups and cross-Region disaster recovery

---

## 3. Hands-on: Create, Attach, Format & Mount an EBS Volume

Provisioning a usable EBS volume involves two phases: attaching it in the AWS Console, then preparing it inside Linux.

### Phase 1: AWS Management Console
1. Open the **EC2 Dashboard** in the AWS Management Console.
2. Under **Elastic Block Store**, select **Volumes** → click **Create volume**.
3. Configure the **volume type**, **size (GiB)**, and **Availability Zone** (must match the target EC2 instance), then click **Create volume**.
4. Select the new volume → **Actions** → **Attach volume**.
5. Choose your EC2 instance, confirm the device name (e.g., `/dev/sdf`), and click **Attach volume**.

> **Device Naming Note:** Modern Linux kernels may expose `/dev/sdf` internally as `/dev/xvdf` or `/dev/nvme1n1` (on Nitro-based instances). Always verify the actual device name with `lsblk` before formatting.

### Phase 2: Format, Mount & Verify on the Instance

```bash
# 1. Confirm the attached disk and its actual device name
lsblk

# 2. Format the new raw volume with ext4 (run ONLY once on a new/empty volume)
sudo mkfs.ext4 /dev/xvdf

# 3. Create a mount point directory
sudo mkdir /data

# 4. Mount the formatted volume to /data
sudo mount -t ext4 /dev/xvdf /data

# 5. Verify mount point, filesystem type, and available space
df -Th
```

> **Important:** `mkfs.ext4` **erases all existing data** on the target disk. Never run it on a volume that already holds data (such as one restored from a snapshot).

### Sample Output

```bash
$ lsblk
NAME       MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
xvda       202:0    0   8G  0 disk
├─xvda1    202:1    0   8G  0 part /
xvdf       202:80   0   1G  0 disk

$ sudo mkfs.ext4 /dev/xvdf
mke2fs 1.46.5 (30-Dec-2021)
Creating filesystem with 262144 4k blocks and 65536 inodes
...

$ sudo mkdir /data
$ sudo mount -t ext4 /dev/xvdf /data

$ df -Th
Filesystem  Type   Size  Used Avail Use% Mounted on
/dev/xvda1  xfs    8.0G  1.5G  6.5G  19% /
/dev/xvdf   ext4   974M   24K  907M   1% /data
```

> **Production Tip:** Entries mounted with `mount` alone do not persist after a reboot. Add the volume's UUID (from `blkid`) to `/etc/fstab` and test with `sudo mount -a` so it remounts automatically on boot.

---

## 4. Hands-on: Cloning a Volume to Another Server via Snapshot

To copy an existing server's data onto a second EC2 instance without detaching or modifying the original disk, create a snapshot and restore a new volume from it.

```mermaid
flowchart LR
    V1["EC2 Server 1<br/>(vol-1: /data)"] --> S["EBS Snapshot<br/>(Point-in-Time Backup)"]
    S --> V2["New Volume (vol-2)<br/>in Server 2's AZ"]
    V2 --> E2["EC2 Server 2<br/>(Mounted at /data-clone)"]
```

### Step-by-Step Workflow
1. **Create a snapshot of Server 1's volume**
   - In the EC2 Console, go to **Elastic Block Store → Volumes**.
   - Select Server 1's volume (`vol-1`) → **Actions → Create snapshot**.
   - Add a clear description/tag and click **Create snapshot**.
2. **Create a new volume from the snapshot**
   - Go to **Elastic Block Store → Snapshots** and select the snapshot.
   - Click **Actions → Create volume from snapshot**.
   - Set the size and **Availability Zone** (must match **Server 2's AZ**) and create the volume (`vol-2`).
3. **Attach the new volume to Server 2**
   - Go to **Volumes**, select `vol-2` → **Actions → Attach volume**, choose **Server 2**, and attach.
4. **Connect to Server 2 and mount it directly**

```bash
lsblk
sudo mkdir /data-clone
sudo mount -t ext4 /dev/xvdf /data-clone
df -Th
```

Notice **`mkfs` is intentionally skipped here**: a volume created from a snapshot already contains the source filesystem and all files, so mounting it makes the cloned data available immediately.

> **Detach/Reattach vs. Snapshot Clone:** Detaching and reattaching moves the *same* volume. Creating a volume from a snapshot gives you an independent *copy* while keeping the original online and untouched.

---

## 5. EBS Snapshots for Backup & Disaster Recovery

An **EBS Snapshot** is a point-in-time backup of a volume stored internally in **Amazon S3** (managed entirely by AWS).

- **Restore Anywhere in the Region**: Create a new EBS volume from a snapshot in any AZ within that Region.
- **AMI Creation**: Snapshots can serve as the backing image for custom AMIs to launch preconfigured EC2 instances.
- **Cross-Region Copies**: Snapshots can be copied to another AWS Region for geographic redundancy and disaster recovery.

---

## 6. Cross-Region Snapshot Copy (Disaster Recovery Setup)

EBS volumes themselves are AZ-bound, so moving data to another AWS Region requires copying a **snapshot**.

```mermaid
flowchart LR
    subgraph Src["Source Region (e.g., us-east-1)"]
        VS["Primary Volume"] --> SS["Snapshot"]
    end

    subgraph Dst["Destination Region (e.g., ap-south-1)"]
        SD["Copied Snapshot"] --> VD["Restored Volume"]
        VD --> ED["Standby EC2 Instance"]
    end

    SS -->|"Copy Snapshot"| SD
```

### Steps
1. **Source Region**: Go to **EC2 → Elastic Block Store → Snapshots** and select the snapshot.
2. **Copy Snapshot**: Click **Actions → Copy snapshot**, choose the **destination Region** (e.g., `ap-south-1` Mumbai), configure encryption/tags if needed, and start the copy.
3. **Switch to the Destination Region**: Go to **Volumes → Create volume**, select the copied snapshot from the **Snapshot** dropdown, choose an AZ, and create the volume.
4. **Attach to Standby EC2**: Attach the restored volume to an EC2 instance running in the destination Region.
5. **Mount & Verify**: Connect via SSH, verify the device name with `lsblk`, create a mount directory, mount the volume (skip `mkfs` since it holds snapshot data), and verify with `df -Th`.

> **Key Rule:** Copy the *snapshot* across Regions—not the volume. Snapshots are what travel between AWS Regions.

---

## 7. Resource Cleanup Checklist

Unattached EBS volumes and leftover snapshots continue accruing charges until explicitly deleted. After completing hands-on practice:

- **Delete Volumes**: EC2 Console → **Elastic Block Store → Volumes** → select lab volumes → **Actions → Delete volume**.
- **Delete Snapshots**: EC2 Console → **Elastic Block Store → Snapshots** → select lab snapshots → **Actions → Delete snapshot**.
- **Check Every Region**: Repeat cleanup in every Region used—including the destination Region from cross-Region snapshot tests.

---

## Quick Recap Table

| Command / Concept | Summary | Practical DevOps Use Case |
| :--- | :--- | :--- |
| **`hostnamectl set-hostname <name>`** | Permanently rename the server | Assigning clear, persistent names to EC2 instances |
| **`lsblk`** | List attached disks, partitions, and real device names | Confirming a newly attached EBS volume is detected by Linux |
| **`df -Th`** | Display disk usage and filesystem types (human-readable) | Verifying whether a volume is formatted and mounted |
| **Amazon EBS** | Persistent, detachable, resizable block storage | Durable storage backing databases, apps, and logs |
| **`mkfs.ext4 /dev/<device>`** | Format a raw disk with `ext4` (one-time only) | Initializing a brand-new EBS volume (never on existing data) |
| **`mount -t ext4 /dev/<device> /<dir>`** | Attach a formatted disk to a directory path | Exposing EBS storage at `/data` or `/data-clone` |
| **Detach & Reattach** | Move the same volume between instances (same AZ) | Replacing an EC2 instance while preserving its disk |
| **Snapshot → New Volume** | Clone an existing volume without touching the original | Copying production data to staging or another AZ |
| **Cross-Region Snapshot Copy** | Replicate a backup into another AWS Region | Standing up disaster-recovery workloads in a secondary Region |
| **Delete Unused Resources** | Remove idle volumes and snapshots in all Regions | Preventing surprise AWS storage bills |
