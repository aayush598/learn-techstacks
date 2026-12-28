# AWS EBS Interview Questions and Answers

## Q1: What is Amazon EBS?
**A:** Amazon Elastic Block Store provides persistent block-level storage volumes for EC2 instances. Volumes persist independently of instance lifecycle (depending on settings).

**Code:**
```bash
aws ec2 describe-volumes
```

## Q2: EBS vs S3?
**A:** EBS is block storage attached to one instance/AZ (like disk). S3 is object storage accessed over API with massive durability and internet-scale access.

**Code:**
```text
OS filesystem/database disk -> EBS
Images/backups/static objects -> S3
```

## Q3: EBS vs EFS?
**A:** EBS is block storage for single-instance (except Multi-Attach cases). EFS is shared NFS filesystem for many instances across AZs.

**Code:**
```text
One EC2 boot/data disk -> EBS
Shared POSIX across many EC2 -> EFS
```

## Q4: What is an EBS volume?
**A:** A virtual disk in a specific AZ that can be attached to EC2 instances in same AZ.

**Code:**
```bash
aws ec2 create-volume --availability-zone us-east-1a --size 100 --volume-type gp3
```

## Q5: What are EBS volume types?
**A:** gp3/gp2 (general SSD), io2 Block Express/io2/io1 (provisioned IOPS SSD), st1 (throughput optimized HDD), sc1 (cold HDD).

**Code:**
```text
Default: gp3; High IOPS DB: io2
```

## Q6: What is gp3?
**A:** General purpose SSD with baseline performance and ability to provision IOPS and throughput independently from size.

**Code:**
```bash
aws ec2 create-volume --volume-type gp3 --size 200 --iops 4000 --throughput 250 --availability-zone us-east-1a
```

## Q7: gp2 vs gp3?
**A:** gp3 offers predictable baseline and independent IOPS/throughput tuning, often better price/performance. gp2 performance scales with size and uses burst credits.

**Code:**
```text
gp2: 3 IOPS/GB with burst
gp3: configure IOPS/throughput separately
```

## Q8: What is io2?
**A:** Provisioned IOPS SSD for critical, latency-sensitive workloads requiring sustained high IOPS and durability.

**Code:**
```bash
aws ec2 create-volume --volume-type io2 --size 500 --iops 20000 --availability-zone us-east-1a
```

## Q9: What is st1?
**A:** Throughput Optimized HDD for large, sequential workloads like big data/log processing. Cannot be boot volume.

**Code:**
```text
st1: sequential throughput workloads
```

## Q10: What is sc1?
**A:** Cold HDD for infrequently accessed, throughput-oriented data at low cost. Not boot volume.

**Code:**
```text
sc1: cold archive-like block data
```

## Q11: Which EBS volumes can be boot volumes?
**A:** SSD types (gp2/gp3/io1/io2) can be boot volumes; HDD (st1/sc1) cannot.

**Code:**
```text
Boot: gp3/io2 etc. Not boot: st1/sc1
```

## Q12: What is IOPS?
**A:** Input/output operations per second. Important for random small I/O workloads like databases.

**Code:**
```text
High IOPS needed for OLTP DB
```

## Q13: What is throughput?
**A:** MB/s data transfer rate. Important for large sequential I/O workloads.

**Code:**
```text
High throughput needed for scans/ETL/logs
```

## Q14: What is latency in EBS context?
**A:** Time for an I/O request to complete. SSD volumes offer lower latency than HDD.

**Code:**
```text
io2/gp3 lower latency than st1/sc1
```

## Q15: How to attach an EBS volume?
**A:** Volume must be in same AZ as instance. Attach then format/mount inside OS.

**Code:**
```bash
aws ec2 attach-volume --volume-id vol-123 --instance-id i-123 --device /dev/xvdf
```

## Q16: How to make EBS available in Linux?
**A:** Check device, create filesystem if new, mount, and add to /etc/fstab.

**Code:**
```bash
lsblk
sudo mkfs -t xfs /dev/xvdf
sudo mkdir /data
sudo mount /dev/xvdf /data
```

## Q17: What is /etc/fstab entry for EBS?
**A:** Persistent mount config used at boot.

**Code:**
```bash
echo 'UUID=xxxx /data xfs defaults,nofail 0 2' | sudo tee -a /etc/fstab
```

## Q18: What does nofail do in fstab?
**A:** Allows system to boot even if volume mount fails (useful to avoid boot hang).

**Code:**
```text
defaults,nofail
```

## Q19: What is EBS snapshot?
**A:** Point-in-time backup of volume stored in S3 (managed). Incremental after first snapshot.

**Code:**
```bash
aws ec2 create-snapshot --volume-id vol-123 --description backup
```

## Q20: How to restore from snapshot?
**A:** Create a new volume from snapshot in target AZ, then attach to instance.

**Code:**
```bash
aws ec2 create-volume --snapshot-id snap-123 --availability-zone us-east-1a
```

## Q21: Can snapshots be copied across regions?
**A:** Yes. Copy snapshot to another region for DR/migration.

**Code:**
```bash
aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-123 --region eu-west-1 --description copy
```

## Q22: Can snapshots be shared across accounts?
**A:** Yes, modify snapshot permissions (and KMS key permissions for encrypted snapshots).

**Code:**
```bash
aws ec2 modify-snapshot-attribute --snapshot-id snap-123 --attribute createVolumePermission --operation-type add --user-ids 123456789012
```

## Q23: What is EBS encryption?
**A:** Encrypts data at rest, data in transit between instance and EBS, snapshots, and volumes created from snapshots.

**Code:**
```bash
aws ec2 create-volume --size 100 --volume-type gp3 --availability-zone us-east-1a --encrypted --kms-key-id <kms-arn>
```

## Q24: What is default EBS encryption?
**A:** Account/region setting to encrypt new EBS volumes and snapshots by default.

**Code:**
```bash
aws ec2 enable-ebs-encryption-by-default
```

## Q25: Can you encrypt an existing unencrypted volume directly?
**A:** No in-place toggle. Create encrypted snapshot/copy then restore encrypted volume.

**Code:**
```text
volume -> snapshot -> encrypted copy -> new encrypted volume
```

## Q26: What KMS permissions are needed for encrypted EBS?
**A:** Key policy/IAM must allow EBS and principals to use key (Encrypt/Decrypt/CreateGrant etc. as required).

**Code:**
```text
Missing KMS grant -> volume/snapshot operations fail
```

## Q27: What is DeleteOnTermination?
**A:** Volume attribute controlling whether EBS is deleted when attached instance is terminated.

**Code:**
```bash
aws ec2 modify-instance-attribute --instance-id i-123 --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"DeleteOnTermination":false}}]'
```

## Q28: Root volume default DeleteOnTermination?
**A:** Typically true by default (root volume deleted on termination) unless changed.

**Code:**
```text
Protect data: set DeleteOnTermination=false for important volumes
```

## Q29: What is EBS Multi-Attach?
**A:** Allows attaching a single io1/io2 volume to multiple Nitro instances in same AZ. Requires cluster-aware filesystem/app.

**Code:**
```text
Do NOT mount normal ext4/xfs simultaneously without cluster FS
```

## Q30: When use Multi-Attach?
**A:** Special clustered applications needing shared block access with their own concurrency control.

**Code:**
```text
Clustered DB/app with cluster-aware FS (not common web apps)
```

## Q31: What is EBS-optimized instance?
**A:** Provides dedicated bandwidth between EC2 and EBS for consistent storage performance.

**Code:**
```text
Most modern instances are EBS-optimized by default
```

## Q32: How to monitor EBS performance?
**A:** CloudWatch metrics: VolumeReadOps, VolumeWriteOps, VolumeThroughputPercentage, VolumeQueueLength, BurstBalance (gp2/st1/sc1).

**Code:**
```bash
aws cloudwatch list-metrics --namespace AWS/EBS --dimensions Name=VolumeId,Value=vol-123
```

## Q33: What is VolumeQueueLength?
**A:** Number of pending I/O requests. High queue length may indicate saturation or insufficient IOPS.

**Code:**
```text
Sustained high queue length + high latency => bottleneck
```

## Q34: What is BurstBalance?
**A:** For burstable volumes (gp2, st1, sc1), remaining burst credits. Low balance causes baseline performance.

**Code:**
```text
BurstBalance near 0 -> throughput/IOPS drops to baseline
```

## Q35: Does gp3 use burst balance?
**A:** gp3 provides baseline performance model differently (no gp2-style burst bucket in same way).

**Code:**
```text
Prefer gp3 for predictable performance
```

## Q36: How to resize an EBS volume?
**A:** Modify volume size/type/IOPS via API; then extend partition/filesystem in OS.

**Code:**
```bash
aws ec2 modify-volume --volume-id vol-123 --size 200
```

## Q37: After increasing EBS size, what next?
**A:** Grow partition and filesystem inside OS (growpart/xfs_growfs/resize2fs).

**Code:**
```bash
sudo growpart /dev/nvme0n1 1
sudo xfs_growfs /data
```

## Q38: Can you decrease EBS volume size?
**A:** No direct shrink. Create smaller volume, copy data, swap volumes.

**Code:**
```text
To shrink: new smaller volume + rsync + mount swap
```

## Q39: Can you change EBS volume type on the fly?
**A:** Yes, Elastic Volumes allows modifying type/size/IOPS while attached (with limits/optimization period).

**Code:**
```bash
aws ec2 modify-volume --volume-id vol-123 --volume-type io2 --iops 10000
```

## Q40: What is volume optimization state?
**A:** After modify-volume, volume may go through optimizing/modifying states while performance changes apply.

**Code:**
```bash
aws ec2 describe-volumes-modifications --volume-ids vol-123
```

## Q41: What is EBS Fast Snapshot Restore (FSR)?
**A:** Pre-warms snapshots to deliver full-performance volumes immediately after creation from snapshot in enabled AZs.

**Code:**
```bash
aws ec2 enable-fast-snapshot-restores --availability-zones us-east-1a --source-snapshot-ids snap-123
```

## Q42: When use FSR?
**A:** When you need to rapidly create many fully performant volumes from snapshot (VDI, test clones, scale-out).

**Code:**
```text
Without FSR, restored volumes may lazy-load from S3
```

## Q43: What is lazy loading from snapshot?
**A:** New volume created from snapshot fetches blocks on first access from S3, causing initial latency penalty.

**Code:**
```text
First read of uncached block -> higher latency
```

## Q44: How to prewarm a restored volume?
**A:** Read all blocks (dd/fio) or enable FSR.

**Code:**
```bash
sudo dd if=/dev/xvdf of=/dev/null bs=1M status=progress
```

## Q45: What is EBS snapshot archive?
**A:** Lower-cost archive tier for snapshots that are rarely accessed and can tolerate restore delay (hours).

**Code:**
```bash
aws ec2 archive-snapshot --snapshot-id snap-123
```

## Q46: What is Recycle Bin for EBS snapshots?
**A:** Retention rules to recover accidentally deleted snapshots for configured period.

**Code:**
```bash
aws dlm create-default-role # and use Recycle Bin/DLM policies
```

## Q47: What is AWS DLM?
**A:** Data Lifecycle Manager automates creation, retention, and deletion of EBS snapshots/AMIs.

**Code:**
```bash
aws dlm create-lifecycle-policy --description "daily" --state ENABLED ...
```

## Q48: Why use DLM?
**A:** Automates backup compliance and retention without custom scripts.

**Code:**
```text
Tag-based backup policy: backup volumes tagged Backup=true daily
```

## Q49: What is AWS Backup for EBS?
**A:** Centralized backup service with policies, vaults, cross-account/cross-region copy, and compliance reporting.

**Code:**
```bash
aws backup start-backup-job --resource-arn arn:aws:ec2:...:volume/vol-123 ...
```

## Q50: DLM vs AWS Backup?
**A:** DLM is EBS-focused lifecycle automation. AWS Backup is centralized multi-service backup management.

**Code:**
```text
Multi-service backup governance -> AWS Backup
```

## Q51: How to move EBS volume to another AZ?
**A:** Snapshot volume, create volume from snapshot in target AZ, attach to instance there.

**Code:**
```text
vol in us-east-1a -> snapshot -> new vol in us-east-1b
```

## Q52: How to move EBS volume to another region?
**A:** Copy snapshot to target region, create volume there.

**Code:**
```text
snapshot copy cross-region -> create volume -> attach
```

## Q53: What is EBS local snapshot?
**A:** Snapshot stored in same region; can be archived or copied. (All standard EBS snapshots are regional.)

**Code:**
```text
Snapshots are regional resources
```

## Q54: What is AZ scope of EBS?
**A:** Volumes are AZ-specific. Must be in same AZ as EC2 instance.

**Code:**
```text
Cannot attach us-east-1a volume to us-east-1b instance
```

## Q55: How to share encrypted snapshot?
**A:** Share snapshot with account and also share KMS key permissions used to encrypt it.

**Code:**
```text
Share snapshot + KMS key grant/policy update
```

## Q56: What is crash-consistent snapshot?
**A:** Snapshot captures data written to EBS at point in time; in-flight app/file system buffers may not be flushed unless quiesced.

**Code:**
```text
For DB consistency: freeze/quiesce app or use DB-aware backup
```

## Q57: How to get application-consistent backup?
**A:** Use VSS on Windows, fsfreeze/quiesce DB, or app-native backup tools coordinated with snapshots.

**Code:**
```bash
fsfreeze -f /data # snapshot # fsfreeze -u /data
```

## Q58: What is EBS direct APIs?
**A:** Snapshot APIs (ListSnapshotBlocks/GetSnapshotBlock/PutSnapshotBlock) for backup vendors to read/write snapshots efficiently.

**Code:**
```text
Used by backup software for incremental changed-block access
```

## Q59: What is volume initialization?
**A:** For restored volumes, blocks are fetched on first access unless prewarmed/FSR enabled.

**Code:**
```text
Initialization impacts first-read latency
```

## Q60: What is NVMe on EBS?
**A:** Nitro instances expose EBS volumes as NVMe devices (names like /dev/nvme1n1) inside OS.

**Code:**
```bash
lsblk -o NAME,SERIAL,SIZE
```

## Q61: How to identify EBS volume on Nitro instance?
**A:** Use NVMe tools or lsblk serial mapping to vol-id.

**Code:**
```bash
sudo nvme id-ctrl -v /dev/nvme1n1 | grep vol
```

## Q62: What is RAID with EBS?
**A:** Striping (RAID 0) can increase performance by combining volumes; mirroring (RAID 1) is usually not preferred over snapshots/replication.

**Code:**
```text
RAID 0 for higher IOPS/throughput; increases blast radius
```

## Q63: Should you RAID 1 EBS?
**A:** Usually no. EBS is already replicated within AZ; RAID 1 wastes cost and write performance.

**Code:**
```text
Prefer snapshots/replication over EBS RAID 1
```

## Q64: How to increase IOPS for database?
**A:** Use io2/io2 Block Express or gp3 with higher provisioned IOPS; ensure instance EBS bandwidth supports it.

**Code:**
```text
Volume IOPS limited by min(volume IOPS, instance EBS limits)
```

## Q65: What is instance EBS bandwidth bottleneck?
**A:** Even if volume supports high IOPS, instance type may cap EBS throughput/IOPS.

**Code:**
```text
Choose instance with sufficient dedicated EBS bandwidth
```

## Q66: How to troubleshoot slow EBS?
**A:** Check CloudWatch queue length/latency/throughput, instance EBS limits, FS mount options, app I/O pattern, burst balance.

**Code:**
```bash
iostat -x 1 10
```

## Q67: What is detach force?
**A:** Force detach can detach volume if normal detach stuck, but risks data corruption if writes in progress.

**Code:**
```bash
aws ec2 detach-volume --volume-id vol-123 --force
```

## Q68: When use force detach?
**A:** Last resort when instance unreachable and volume stuck attaching/detaching. Ensure no writes pending.

**Code:**
```text
Prefer graceful OS unmount before detach
```

## Q69: What is stuck in attaching state?
**A:** Can happen due to instance OS/driver issue or stale attachment. Check instance status and consider force detach carefully.

**Code:**
```bash
aws ec2 describe-volumes --volume-ids vol-123
```

## Q70: Can one EBS attach to instances in different AZs?
**A:** No. EBS is AZ-bound.

**Code:**
```text
Same AZ only
```

## Q71: How to back up root volume?
**A:** Create snapshot/AMI; ensure app consistency if needed.

**Code:**
```bash
aws ec2 create-image --instance-id i-123 --name app-ami --no-reboot
```

## Q72: AMI vs snapshot?
**A:** AMI includes boot metadata and block device mappings; snapshots are underlying volume backups. AMI creation creates snapshots.

**Code:**
```text
AMI = launch template from image; Snapshot = volume backup
```

## Q73: What is EBS volume status check?
**A:** EBS reports status (ok, impaired, warning) and IO performance status.

**Code:**
```bash
aws ec2 describe-volume-status --volume-ids vol-123
```

## Q74: What is EBS io2 durability?
**A:** io2 is designed for high durability (99.999%) compared to general SSD classes (per AWS specs).

**Code:**
```text
Mission-critical DB -> io2/io2 BX
```

## Q75: What is EBS volume attachment limit?
**A:** Depends on instance type. Also OS device limits apply.

**Code:**
```text
Check instance type max EBS attachments
```

## Q76: How to encrypt by default per region?
**A:** Enable EBS encryption by default in each region and set default KMS key.

**Code:**
```bash
aws ec2 enable-ebs-encryption-by-default --region us-east-1
```

## Q77: Can you change CMK for default encryption?
**A:** Yes, set default KMS key ID for EBS encryption by default.

**Code:**
```bash
aws ec2 modify-ebs-default-kms-key-id --kms-key-id <kms-arn>
```

## Q78: How to copy encrypted snapshot to another region?
**A:** Specify destination region and KMS key in destination region.

**Code:**
```bash
aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-123 --region eu-west-1 --kms-key-id <eu-kms-key> --encrypted
```

## Q79: What are EBS performance metrics to alarm on?
**A:** High queue length, high latency (via OS), burst balance low, throughput/IOPS limits hit, volume impaired status.

**Code:**
```text
Alarm BurstBalance < 20% for gp2
```

## Q80: What is cloud-init and EBS mounting?
**A:** Cloud-init/user data can format/mount volumes on first boot; be careful not to reformat existing data.

**Code:**
```bash
# only mkfs if filesystem not present
blkid /dev/xvdf || mkfs.xfs /dev/xvdf
```

## Q81: How to prevent accidental data loss on mount scripts?
**A:** Check for existing filesystem before formatting; use UUID in fstab.

**Code:**
```bash
if ! blkid /dev/xvdf; then mkfs.xfs /dev/xvdf; fi
```

## Q82: What is EBS volume tagging?
**A:** Tags help cost allocation, backup policies (DLM/AWS Backup), and automation.

**Code:**
```bash
aws ec2 create-tags --resources vol-123 --tags Key=Backup,Value=daily
```

## Q83: How to audit EBS API actions?
**A:** Use CloudTrail for CreateVolume, DeleteVolume, CreateSnapshot, ModifyVolume etc.

**Code:**
```bash
aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceType,AttributeValue=AWS::EC2::Volume
```

## Q84: How to protect snapshots from accidental delete?
**A:** Use Recycle Bin retention rules and IAM least privilege; use AWS Backup vault lock for compliance.

**Code:**
```text
Recycle Bin + restricted delete permissions
```

## Q85: What is AWS Backup Vault Lock?
**A:** WORM-like protection preventing deletion/tampering with backups during retention period (compliance mode).

**Code:**
```text
Use for immutable backup compliance requirements
```

## Q86: When to use instance store over EBS?
**A:** For temporary high-speed cache/scratch where data loss is acceptable.

**Code:**
```text
Ephemeral cache -> instance store
```

## Q87: When to use EBS over instance store?
**A:** When data must persist across reboot/stop and needs snapshots/backup.

**Code:**
```text
Transactional DB on EC2 -> EBS
```

## Q88: EBS best practices?
**A:** Encrypt by default, tag volumes, automate snapshots/backups, monitor performance, right-size type/IOPS, use gp3 where appropriate, test restores.

**Code:**
```text
Encrypt + backup + monitor + test restore
```
## Q89: What is `VolumeIdleTime` metric?
**A:** Time (seconds) when no read/write IO was submitted. Can indicate underutilized volume.

**Code:**
```text
High VolumeIdleTime on expensive io2 => overprovisioned
```

## Q90: How to identify noisy-neighbor style issue on EBS?
**A:** EBS is network-attached; check instance EBS bandwidth contention, other volumes on same instance, and queue/latency metrics.

**Code:**
```bash
iostat -xz 1
```

## Q91: What is EBS-optimized throughput dedicated?
**A:** Dedicated bandwidth for EBS traffic separate from general network on many instance types.

**Code:**
```text
Choose instance with enough EBS-dedicated Mbps/IOPS
```

## Q92: How to migrate root volume to gp3?
**A:** Modify volume type to gp3 (elastic volume) or snapshot+restore; monitor optimization.

**Code:**
```bash
aws ec2 modify-volume --volume-id vol-root --volume-type gp3
```

## Q93: What is a snapshot lifecycle policy by tag?
**A:** DLM policy targets volumes with tags (e.g., Backup=true) and creates snapshots on schedule.

**Code:**
```text
Target tag: Backup=true; Schedule: daily 01:00 UTC; Retain 7
```

## Q94: How to restore specific file from EBS snapshot?
**A:** Create volume from snapshot, attach to helper instance, mount read-only, copy file, then detach/delete.

**Code:**
```bash
sudo mount -o ro /dev/xvdf1 /mnt/snap
cp /mnt/snap/etc/app.conf /tmp/
```

## Q95: What is read-only mount for forensics?
**A:** Mount restored snapshot volume read-only to preserve evidence.

**Code:**
```bash
sudo mount -o ro,noload /dev/xvdf1 /mnt/forensic
```

## Q96: What is EBS fast snapshot restore cost consideration?
**A:** FSR charges per DSU-hour per AZ/snapshot; enable only where needed.

**Code:**
```text
Enable FSR for production golden snapshot in active AZs only
```

## Q97: How does EBS support DR?
**A:** Use snapshots copied cross-region, AMIs, AWS Backup cross-region copy, and tested restore procedures.

**Code:**
```bash
aws ec2 copy-snapshot --source-region us-east-1 --source-snapshot-id snap-123 --region ap-south-1
```

## Q98: What is the difference between snapshot and AMI for DR?
**A:** Snapshot restores one volume; AMI can restore full instance launch config including all mapped volumes and boot settings.

**Code:**
```text
Full server recovery -> AMI; Single data disk restore -> snapshot
```

## Q99: How to prevent public sharing of snapshots?
**A:** Use IAM/SCP restrictions and monitoring; avoid modifying createVolumePermission to public.

**Code:**
```bash
aws ec2 describe-snapshot-attribute --snapshot-id snap-123 --attribute createVolumePermission
```

## Q100: EBS interview summary?
**A:** EBS is AZ-scoped persistent block storage for EC2. Key topics: volume types, IOPS/throughput, snapshots, encryption, resizing, performance, AZ limits, and backup/DR.

**Code:**
```text
Pick right type + encrypt + snapshot/backup + monitor + right-size
```
