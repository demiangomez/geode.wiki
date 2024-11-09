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
```

# AlterETM.py

**Overview**  
Program to alter the default ETM parameters for each station. The command can be executed on several stations at the same time. It is also possible to alter parameters for PPP and GAMIT simultaneously.

**Arguments**  
- `stnlist`:  
  List of networks/stations to process given in `[net].[stnm]` format or just `[stnm]` (separated by spaces; if `[stnm]` is not unique in the database, all stations with that name will be processed). Use keyword `all` to process all stations in the database. If `[net].all` is given, all stations from network `[net]` will be processed. Three-letter ISO 3166 international standard codes can be provided (always in uppercase) to select all stations within a country. If a station name is given using a `*` in front (e.g., `*igs.pwro` or `*pwro`), then the station will be removed from the list. If `*net.all` or ISO country code was used (e.g., `*igs.all` or `*ARG`), then remove the stations within this group. Wildcards are accepted using the regex postgres convention. Use `[]` to provide character ranges (e.g., `ars.at1[3-5]` or `ars.[a-b]x01`). Char `%` matches any string (e.g., `ars.at%`). Char `|` represents the OR operator that can be used to select one string or another (e.g., `ars.at1[1|2]` to choose at11 and at12). To specify a wildcard using a single character, use `_` (equivalent to `?` in POSIX regular expressions). Alternatively, a file with the station list can be provided (using all the same conventions described above). When using a file, `*` can be replaced with `-` for clarity in removing stations from `.all` lists.

- `-fun`, `--function_type`:  
  Specifies the type of function to work with. Can be polynomial (p), jump (j), periodic (q), or bulk earthquake jump removal (t). Each type accepts specific arguments:
  
  - `p {terms}`: Specifies the number of polynomial terms in the ETM, e.g., `terms = 2` for constant velocity, `terms = 3` for velocity + acceleration.
  - `j {action} {type} {date} {relax}`: Action can be `+` (add jump) or `-` (remove jump); `type = 0` is mechanical, `type = 1` is geophysical; `date` is the event date in accepted formats (e.g., `yyyy/mm/dd`, `yyyy_doy`, `gpswk-wkday`, `fyear`); and `relax` is a list of relaxation times for logarithmic decays (used only when `type = 1`, ignored when `type = 0`).
  - `q {periods}`: Specifies periods as a list in days (1 yr = 365.25).
  - `t {max_magnitude} {stack_name}`: Removes any earthquake with magnitude ≤ `max_magnitude` from the specified stations' trajectory models. If GAMIT solutions are invoked, provide the `stack_name` to obtain the ETMs of the stations.
  - `m {stack_name} [start_date] [end_date|days]`: Removes mechanical jumps between specified dates. If no dates are provided, removes all mechanical jumps. If only the first date is provided, removal starts from that date. To specify a duration, use `{start_date} {days}`.

- `-soln`, `--solution_type`:  
  Specifies the solution type (`ppp`, `gamit`) that this command will affect. If left empty, ETMs for both PPP and GAMIT will be affected. Use `gamit` to affect only GAMIT ETMs, or `ppp` for only PPP ETMs.

- `-print`, `--print_params`:  
  Prints the parameters present in the database for the selected stations.

**Usage**  
```bash
./AlterETM.py [options]
```

# DownloadSources.py

**Overview**  
No description found in the ArgumentParser setup.

**Arguments**  
- `stnlist`:  
  List of networks/stations to process given in `[net].[stnm]` format or just `[stnm]` (separated by spaces; if `[stnm]` is not unique in the database, all stations with that name will be processed). Use keyword `all` to process all stations in the database. If `[net].all` is given, all stations from network `[net]` will be processed. Three-letter ISO 3166 international standard codes can be provided (always in uppercase) to select all stations within a country. If a station name is given using a `*` in front (e.g., `*igs.pwro` or `*pwro`), then the station will be removed from the list. If `*net.all` or ISO country code was used (e.g., `*igs.all` or `*ARG`), then remove the stations within this group. Wildcards are accepted using the regex postgres convention. Use `[]` to provide character ranges (e.g., `ars.at1[3-5]` or `ars.[a-b]x01`). Char `%` matches any string (e.g., `ars.at%`). Char `|` represents the OR operator that can be used to select one string or another (e.g., `ars.at1[1|2]` to choose at11 and at12). To specify a wildcard using a single character, use `_` (equivalent to `?` in POSIX regular expressions). Alternatively, a file with the station list can be provided (using all the same conventions described above). When using a file, `*` can be replaced with `-` for clarity in removing stations from `.all` lists.

- `-date`, `--date_range`:  
  Date range to check given as `[date_start]` or `[date_start]` and `[date_end]`. Allowed formats are `yyyy.doy` or `yyyy/mm/dd`.

- `-win`, `--window`:  
  Download data from a given time window determined by `today - {days}`.

- `-np`, `--noparallel`:  
  Execute command without parallelization.

**Usage**  
```bash
./DownloadSources.py [options]
```