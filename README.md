# Runbook — Migrating an OCI Compute Instance to a Different Shape


## 1. Purpose and migration path

Migrate an OCI Compute instance from its current shape to a target shape while protecting data and validating the service after the change. This guide is not tied to a specific processor family or shape generation.

The available shapes offered under **Edit shape** depend on the source/original image used when the instance has been launched. 
An older image might not list a newer shape as compatible, even when its operating system can technically run on that shape.

| Situation | Migration path |
| --- | --- |
| The source image already lists the target shape as compatible, and the transition is supported | **Case 1:** back up => Edit shape => restart => validate |
| The source image does not list the target shape. The instance runs Linux and supports boot volume replacement | **Case 2 Linux:** back up => create custom image => add target shape compatibility => Replace boot volume using that image => Edit shape => restart => validate |
| The source image does not list the target shape. The instance runs Windows and does not support boot volume replacement | **Case 2 Windows:** back up => create custom image => add target shape compatibility => create a new instance => cut over => validate |

**Adding a shape to a custom image declares compatibility but it does not install drivers or change the system architecture.** 

- This guide covers instances and supported shape transitions.
- An x86/Arm conversion, a shape that cannot be edited, a Marketplace restriction, or an OS/driver incompatibility requires an appropriate separate procedure.
- A missing target shape can have causes other than the image compatibility declaration, identify the actual restriction before proceeding.

### 1.1 Youtube video
[Migrating to a new shape on OCI - Step-By-Step  ](https://youtu.be/mXr5sosWdvI?si=FJFEfJIy7bMdO70w)


## 2. Inventory and shared prerequisites

### 2.1 Change worksheet

| Item | Information to record |
| --- | --- |
| Instance / OCID / compartment / region | `<complete>` |
| Availability Domain / Fault Domain | `<complete>` |
| OS / version / architecture / source image OCID | `<complete>` |
| Current shape / OCPUs / memory | `<complete>` |
| Target shape / OCPUs / memory | `<complete>` |
| Boot volume and data volumes | `<OCID, size, performance, attachment, mount point or drive letter>` |
| VNICs / MAC addresses / private IPs / subnets / NSGs | `<complete>` |
| Public IP / Ephemeral or Reserved / OCID | `<complete>` |
| DNS / load balancer / dependencies | `<complete>` |
| Services / scheduled tasks / agents / licenses | `<complete>` |
| RPO / RTO / rollback decision deadline | `<complete>` |
| Backups / tested restore procedure / rollback duration | `<references>` |

### 2.2 Preparation

- [ ] Verify the Compute, image, volume, network, and encryption key permissions required for the chosen path.
- [ ] Check quotas, service limits, and available capacity for both the target and rollback.
- [ ] Verify OS support, storage/network drivers, boot mode, and licensing.
- [ ] Size OCPUs and memory; check network limits and the supported number of VNICs.
- [ ] Test SSH or RDP access and prepare emergency console access.
- [ ] Define application shutdown, startup, and acceptance test procedures.
- [ ] Record baseline performance and existing errors.
- [ ] Prepare updates to infrastructure as code, monitoring, and operating procedures.
- [ ] Rehearse the chosen path and confirm rollback fits within the maintenance window.

### 2.3 Recommended full OS update before testing a new shape

Whenever possible, I recommend performing a full OS update before testing a new shape. 
Apply the latest applicable updates within the supported OS release, including kernel, system packages, and supported drivers as appropriate, following the OS vendor's guidance and application compatibility requirements. 

This recommendation concerns updates within the current release. A major OS version upgrade is a separate change. Use the following sequence to retain a recovery point on each side of the update:

1. **Back up before the OS update.** Follow Section 3 to create application-consistent backups of the boot volume and required data volumes. Record backup OCIDs and wait until all backups are available. Confirm that a tested restore procedure exists before proceeding.
2. **Perform the full OS update on the current shape.** Use the approved update procedure and repositories. Complete any required reboots so the updated kernel and drivers are active.
3. **Validate the updated system on the current shape.** Confirm OS startup, administrative access, networking, storage, agents, and application health. Resolve update-related issues before introducing a shape change.
4. **Back up again after the update and validation.** Create a second boot volume backup and wait until this backup is available. Retain the pre-update backup as a separate recovery point.

## 3. Back up before making any change

This section applies to all paths, including a straightforward **Edit shape** operation.

1. **Shut down services gracefully**, followed by the OS
2. **Back up the boot volume.** From the instance details, identify the boot volume and open **Backups => Create boot volume backup**. Select a full backup type.
3. **Back up data volumes.** Create the required backups, or use the agreed volume group procedure to maintain consistency. Separately protect any local storage and external data.
4. **Wait until every backup is available.** Do not proceed while a required backup is still running or has failed.

**A custom image captures ONLY the boot disk, it does not replace backups of attached data volumes.** If writes resume after the backup or image capture, plan a final synchronization: the image does not include subsequent changes.


## 4. Case 1 — The source image already supports the target shape

Applies to Linux and Windows when the transition is supported.

1. Open **Compute => Instances => instance**.
2. Complete the backups in section 3 and record the original configuration.
3. Shut down the application and then the OS gracefully to control the interruption.
4. Prepare attachments: if multiple block volumes are attached, unmount them or take them offline cleanly, then detach them. Preserve their mapping to mount points or drive letters. Also remove VNICs **that exceed** the target shape's limits, **if necessary.**
5. Open **Edit shape**. Depending on the Console layout, use **More actions => Edit** and navigate to the shape section.
6. Select the processor family and target shape. For a flexible shape, enter the approved OCPU and memory values.
7. Save and wait for the operation to finish. Start the instance if it was stopped. If it was running, OCI performs the reboot associated with the shape change. An additional reboot is unnecessary once that cycle has completed.
8. Restore any prepared attachments, check network interfaces, and complete section 8 before reopening traffic.

**Expected result:** the same instance and OCID, now using the target shape. Verify IP addresses, VNICs, and attachments after the change. If the target shape is unavailable, identify the cause, use case 2 when the cause is missing image compatibility metadata.

## 5. Case 2 — Create a custom image and add shape compatibility

This preparation is shared by Linux and Windows. Continue with section 6 or section 7 afterward.

1. Complete section 3 and keep writes suspended to maintain a consistent capture point.
2. Prepare for booting without data disks: ensure a missing mount will not block startup. On Linux, back up and adjust `/etc/fstab` if necessary, and record the changes to reverse later. Cleanly prepare iSCSI sessions and any detachments required by the image creation procedure.
3. **For Windows, shut down the instance from within the OS before capture**.
4. In the instance details, select **More actions => Create custom image**, choose the compartment, and enter a descriptive name. Allow for the interruption associated with image capture.
5. Wait until the image is **Available**. Verify that the source application has not resumed accepting writes after an automatic restart.
6. Open **Compute => Custom images => image => Edit details**.
7. Add the target shape(s) to the compatible shapes list.
8. Save and verify the compatibility list.
9. **Optional:** Launch an isolated test instance from this image on the target shape. Check access, drivers, disks, and applications. Disable jobs or services that could cause duplicate processing.

If testing fails, correct the image or select another migration method before production. For Windows, address generalization and identity requirements according to the server's role; do not run Sysprep without an application-appropriate procedure.

## 6. Case 2 Linux — Replace the boot volume, then change the shape

**Approach:** use **Replace boot volume** with the tested custom image to associate it with the instance, then select the new shape. The existing instance is retained.

Prerequisites: boot volume replacement must be supported and launch options must be compatible. This feature excludes Windows and Marketplace images.

1. Confirm that the captured state is the intended replacement state. Replacement does not merge changes made to the old disk after capture. Recreate the image if necessary.
2. Keep traffic and writes suspended. Record data volume attachments and their state.
3. On the instance, open **Storage => Boot volume => Replace boot volume**.
5. Enable **Preserve boot volume** to retain the previous boot disk.
6. Under **Replace by**, select **Image**, then select the custom image or enter its OCID. Verify the compartment and confirm **Replace**.
7. Wait for replacement to finish. OCI stops the instance and returns it to its previous lifecycle state. Start it if it remains stopped. Verify boot and the image now associated with the instance.
8. Open **Action => More actions => Edit**. The target declared in the replacement image should now be selectable, subject to other restrictions and resource availability.
9. Apply the shape change using steps 3–8 of section 4, then complete acceptance testing in section 8.

If the target remains unavailable, check the associated image OCID, its compatibility entries, and transition restrictions. Diagnose the issue before attempting another replacement.

**Expected result:** the instance OCID, Vnic mac address and IPs are retained, a new boot volume is created from the custom image, and the new shape is applied. This path can involve one stop/start cycle for boot volume replacement and another for the shape change.

## 7. Case 2 Windows — Create a new instance

The boot volume replacement feature does not support Windows. Create a new instance from the tested custom image and select the target shape directly during creation.

### 7.1 Choose the network strategy

| Option | Primary private IP | Public IP | Rollback |
| --- | --- | --- | --- |
| Retain the old instance | Use a different IP for the target; stopping the source does not release its IP | A reserved public IP can be reassigned | Source remains available; keep it isolated after cutover |
| Terminate the old instance before creating the final target | Reuse the old address in the same subnet after release, if it is still available | Reusable if reserved and retained | Requires reconstruction |

An **Ephemeral** public IP cannot be transferred or converted to a reserved public IP while retaining its address. To preserve the public IP, verify during preparation that it is **Reserved**. The primary private IP remains attached to the source until termination, secondary private IPs have separate move capabilities.

### 7.2 Create the target and cut over

1. Confirm backups, successful image testing, and the absence of uncaptured changes. Plan data volume recovery and the handling of Windows identity, domain membership, and licensing.
2. **If retaining the source:** stop or isolate it. Create the target with a different primary private IP and prepare the DNS, load balancer, or client cutover. Prevent naming and identity conflicts between the servers.
3. **If terminating the source to reuse its primary private IP:** verify image availability, backups, the reconstruction plan, and volume retention. Cleanly detach the required disks, preserve the reserved public IP, and terminate the instance while retaining its boot volume. Wait for the private IP to be released. After termination, the source cannot simply be restarted.
4. From **Custom images**, select **Create instance**. Choose the target shape and OCPU/memory settings, then configure placement, networking, NSGs, and storage.
5. To reuse the old private IP, select the same subnet and explicitly enter the released address. Do not rely on automatic allocation to select it.
6. If using a reserved public IP, avoid assigning an ephemeral public IP, then reassign the reserved IP to the target's private IP. Preserve the reserved public IP object; do not delete it.
7. Reattach retained data volumes using compatible placement, or restore them from backup. Verify Windows disks and drive letters. **Do not initialize or format a disk containing the expected data.**
8. Restore agents, network rules, backup configuration, and access. Keep only one server active for writes and complete section 8 before reopening traffic.

### 7.3 New instance identity

Even when IP addresses are reused, the target is a new resource.

| Item | Impact |
| --- | --- |
| Instance OCID | New; update references and IAM rules targeting the old OCID |
| VNICs, MAC addresses, and private IP objects | New; check licensing and dependencies |
| Boot volume | New volume created from the image |
| Data volumes | OCIDs retained when original volumes are reattached; new OCIDs when restored |
| Windows hostname, domain membership, and OS identity | Verify according to image preparation; do not assume they are automatically regenerated |
| Monitoring, backups, tags, and inventory | Explicitly reapply or verify |

## 8. Acceptance testing and return to service

| Check | Acceptance criterion / evidence |
| --- | --- |
| Compute | Shape, OCPUs, and memory match the change worksheet |
| OS / administration | Boot completed; SSH/RDP and emergency access work |
| Network | Expected IPs, DNS, routes, NSGs, VNICs, and traffic flows verified |
| Storage | All required volumes present, mounted, and accessible with correct permissions |
| Application / data | Services running, business transaction successful, data consistency verified |
| Performance | CPU, memory, latency, throughput, and errors within thresholds agreed before migration |
| Operations | Agents, logs, alerts, backups, and licenses working |

1. Start services in the agreed order and run the tests.
2. Obtain acceptance from the application owner.
3. Gradually restore traffic and writes; monitor for `<agreed duration>`.
4. Update the change ticket, inventory, and infrastructure as code with actual resource identifiers.
5. Retain previous resources, images, and backups for the agreed retention period. Schedule cleanup after final acceptance.

## 9. Rollback

Trigger rollback if boot fails, data is lost, the application fails, a blocking threshold is exceeded, or the rollback decision deadline is reached without acceptance. Suspend traffic and writes first.

| Path | Rollback action |
| --- | --- |
| Case 1 | Restore the original shape, OCPUs, and memory, subject to capacity; restart and repeat acceptance testing |
| Case 2 Linux | Return to the original shape if necessary, then restore the preserved original boot volume using the prepared compatible procedure; restore from backup if required |
| Case 2 Windows, source retained | Isolate the target, reconcile data if it accepted writes, restore networking and volumes to the source, then return it to service |
| Case 2 Windows, source terminated | Reconstruct from the retained boot volume or a backup; restore networking, data, and configuration, then validate |

Reverting the shape does not restore data. Before restarting an old image or instance, account for writes made since cutover. Never allow two systems to write simultaneously to the same data unless the architecture explicitly supports it.

## 10. Technical references

- **[R1]** [OCI_ComputeCapacityReport](https://github.com/Olygo/OCI_ComputeCapacityReport)
- **[R2]** [OCI_Console-Connections](https://github.com/Olygo/OCI_Console-Connections)
- **[R3]** [OCI_Compute_Instance_BreakGlass](https://github.com/Olygo/OCI_Compute_Instance_BreakGlass)
- **[R4]** [OCI_Cloning_Windows_Instances](https://github.com/Olygo/OCI_Cloning_Windows_Instances)
- **[R5]** [OCI_Windows_Instances_Backup-Restore](https://github.com/Olygo/OCI_Windows_Instances_Backup-Restore)
- **[R6]** [OCI_Windows_In-Place_Migration](https://github.com/Olygo/OCI_Windows_KMS_Activation_Guide)
- **[R7]** [OCI_Windows_KMS_Activation_Guide](https://github.com/Olygo/OCI_Windows_In-Place_Migration)
- **[R8]** [Changing the Shape of an Instance](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/resizinginstances.htm)
- **[R9]** [Editing Custom Images](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/custom-images-edit.htm)
- **[R10]** [Creating Custom Images](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/custom-images-create.htm)
- **[R11]** [Replacing a Boot Volume](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/replacingbootvolume.htm)
- **[R12]** [Creating a Boot Volume Backup](https://docs.oracle.com/en-us/iaas/Content/Block/Tasks/create-bv-boot-volume-backup.htm)
- **[R13]** [Public IP Addresses](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingpublicIPs.htm)
- **[R14]** [Private IP Addresses](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingIPaddresses.htm)
