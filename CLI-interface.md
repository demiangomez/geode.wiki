# ArchiveService.py

**Overview**  
No description found in the ArgumentParser setup.

**Arguments**  
- `-purge`, `--purge_locks`:  
  Delete any network starting with '?' from the stations table and purge the contents of the locks table, deleting the associated files from `data_in`.

- `-np`, `--noparallel`:  
  Execute command without parallelization.

**Usage**  
```bash
./ArchiveService.py [options]
