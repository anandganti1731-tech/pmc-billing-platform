# Failure \& Postmortem Log

## \[YYYY-MM-DD] Short Title

* **Symptom:**
* **Checks:**
* **Root Cause:**
* **Fix \& Prevention:**











**## \[2026-12-20] Inode Exhaustion ("No space left on device" with Free Disk Space)**

**- \*\*Symptom:\*\* File creation failed with `No space left on device` on `/mnt/inode-lab` (`/dev/loop0`) while `df -h` showed only 1% disk space used (5.2M free).**

**- \*\*Checks:\*\***

&#x20; **- `df -h /mnt/inode-lab` -> 1% space used (misleading).**

&#x20; **- `df -i /mnt/inode-lab` -> 256/256 inodes used (`100% IUse%`).**

&#x20; **- `du -sh /mnt/inode-lab/\*` -> showed `spam/` as only 12K (missed zero-byte file bloat).**

&#x20; **- `du --inodes -d 1 /mnt/inode-lab | sort -rn` -> pinpointed `/mnt/inode-lab/spam` holding 245 inodes.**

**- \*\*Root Cause:\*\* 244 zero-byte files exhausted the fixed inode table on an `ext4` filesystem without consuming meaningful data blocks.**

**- \*\*Fix \& Prevention:\*\* Deleted files safely with `find /mnt/inode-lab/spam -type f -delete` (avoids `Argument list too long` from `rm \*` at scale) and verified inode count dropped from 247 to 3. Prevention: alert on `df -i` (`IUse%`) alongside `df -h`, and enforce log/temp file cleanup jobs.**

