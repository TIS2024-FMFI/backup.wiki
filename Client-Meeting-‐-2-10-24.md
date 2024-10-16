# Meeting Summary

**Date**: 02/10/2024
**Attendees**: Renis Cenga, Alberto Cortes, Eric Ayestaran, Ailin Xie, Pavel Petrovič

---

## 1. Meeting Overview:
We talked with the client about their needs for a backup system for their web, which run on a server. The focus was on setting up full and incremental backups that are flexible and save storage space.

---

## 2. Discussion Points:
- **Full and Incremental Backups**:  
  The client wants two types of backups:
  - **Full Backup**: Save everything from the web, scheduled once in a while (weekly or monthly).
  - **Incremental Backup**: Save only new or changed data, scheduled more often (daily).

- **Storage Efficiency**:  
  - Keep incremental backups until the next full backup.
  - Delete old incremental backups after a full backup.
  - Avoid backing up unnecessary files like cache, and focus on important data.

- **Automation**:  
  The system should run backups automatically on a set schedule.

- **Data Restoration**:  
  The client wants it to be easy to restore the data if something goes wrong, so the system can quickly go back to the last saved backup.

---

## 3. Next Steps:
- Start working on the system requirements based on the client’s needs..

