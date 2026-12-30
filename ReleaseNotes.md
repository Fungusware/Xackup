Release Notes
=============

Find out what has changed in the Stable and Early Access versions.

###### Version 3.0.x (Xackup Server)

Xackup Server is the Xackup service with a web page you manage from any browser. Install it from the Xackup Server section of the README.

* Cloud and network storage locations (S3, Azure Blob, SFTP, FTP/FTPS, SMB and NFS) are part of the Elite edition and Xackup Server. Restoring from them is not limited. (3.26.1230.0858)
* New: back up to and restore from S3, Azure Blob, SFTP, FTP/FTPS, SMB and NFS directly, using saved locations. Full and differential backups. Nothing needs to be mounted on the Xen server. (3.26.1230.0809)
* Shares and NFS exports can still be mounted by the Xen server if you prefer, and you can switch a location between the two.
* The location editor works in steps, shows what each storage type needs and which way the data goes, and gives fuller test results.
* The desktop app has the same saved locations.
* Fixed: a backup that is not on the storage afterwards is reported as failed; compressed restores from FTP and S3; Chrome password pop-ups on storage and job password boxes.
* Old-format deduplication is no longer offered for new jobs.
* Fix: restoring from a mounted share or export could fail and hang when the backup was in a sub folder. (3.26.1228.1226)
* Fix: a run that stopped with an error could be shown as Succeeded. (3.26.1228.0742)
* Fix: restoring a differential backup from a share failed when the folder was entered with a leading slash or backslash. (3.26.1221.2236)
* New: Schedules show the days and time each job really runs, in the server's time. (3.26.1203.0921)
* Fix: the top bar could keep the name of a job you had left. It now shows status only.
* The licence serial number is hidden until you press Show.
* Easier to read: better contrast, larger hints, clearer disabled buttons and keyboard focus.
* New: job backups made by old 2.x versions (backup-xackup-jobs.json) can be imported, with their servers and backup locations. Schedules are not carried over. (3.26.1202.2348)
* Fix: when a server could not be reached or the sign-in failed, Xackup waited about two minutes before finishing the run or the server test.
* A failed connection is shown once in the run log, without the technical trace, and the "What went wrong" checks no longer repeat the same message.
* A run that fails before it reaches any VM is now kept in the job's history, so charts and the share of runs that passed include it. This applies to runs from 3.26.1130.0147 on.
* The job page shows with an arrow that each recent run can be opened. "Left" is now "Remaining" for running jobs.
* New: easier job lists. A list of groups sits beside the jobs, each job is one line, search covers all groups (press /), and the chosen group is remembered in your browser.
* New: pin the jobs you use most, and they appear as cards at the top. Job lists show a small chart of each job's recent runs: the colour is the result and the height is how long it took. Schedules use the same layout, and Restore has a search.
* Pages use more of the width of the screen.
* Testing a server shows whether the API and SSH steps worked and what to check, and says when SSH is turned off on the host. A backup job that cannot connect by SSH gives the same advice.
* New: when a run fails, Xackup checks the Xen server connection, SSH and the backup destination, and the run log page shows what it found.
* Fix: a VM filter that cannot be understood (such as nam=web or name=) selected every VM. The job now fails and says why. Spaces around the parts of a filter are allowed.
* Fix: before and after tasks that fail or time out now show in the job log, and a task that times out is stopped. The result of the job is not changed.
* Fix: a migration or replication that cannot sign in to its destination now says so in the diagnosis.
* Fix: the support file now masks a password written as unzip -p -P password.
* Legacy de-duplication needs Windows. On Linux and Synology the log now says so: use Differential instead.
* Synology: the account to give access to your backup share is XackupServer.
* New: Support file on the run log page. It makes a zip to send to support, with passwords and keys masked. Server addresses, user names, paths and VM names are included, so look through it before you send it.
* Testing a location now writes, reads back, renames and deletes a real file, including through a Xen server mount. A location that cannot be written to now fails the test.
* Error advice is shown for VM errors too, and only where there is something you can do about it. The job page links to the log of the last run.
* Synology: install only with the Synology package. A DSM update can remove an install made with the Linux script, and the Linux installer now stops on a Synology.
* New: Xackup Server runs as a service on Windows x64, Linux x64 and ARM64 (systemd). On a Synology NAS, use the Synology package. Scheduled jobs run on the server, so nobody has to be signed in.
* New: XenServer 6.5 and older hosts. They predate JSON-RPC, which the current XenServer SDK needs, so adding one failed with "unexpected error encountered while parsing value: <". Xackup now falls back to XML-RPC for such a host by itself: the normal login is tried first, and only if it fails this way is it retried once through the XML-RPC bridge. Current hosts connect exactly as before. Backups, snapshots, exports and the server test were checked on a XenServer 6.5.0 host. A 6.5 host cannot import a VM exported by a newer host, so restoring or replicating to 6.5 from a newer host is refused by the host.
* Saved servers: the list now shows the saved locations that are mounted through a server ("Used by 2 locations"), not only jobs. Before, it said "Not used by any job" for a server that Remove then refused because locations used it.
* Testing a saved server or saved location from its edit dialog now shows the result in a pop-up over the editor. It used to appear below the fields, where it was easy to miss.
* One-line install for Windows (PowerShell) and Linux (shell), or unzip the package and run the installer. It starts at boot, listens on port 19177 and opens the firewall port when asked.
* Upgrades in place and keeps jobs, saved servers and locations, users and the license. When a newer release exists, the web page shows an Update available button with the command to run. A Windows server installed in the default folder can also update itself with Update now.
* The Windows installer can install the Xackup desktop app with the server. The desktop app connects to the server on the same computer.
* Sign in with Viewer and Operator accounts. A new install has one account, xackup, and asks for a new password at the first sign-in.
* Overview: the 24 hour backup window, what is running now, what needs attention, and the last 30 days.
* Live: every running job with the progress of each VM.
* Jobs: Backup, Migration and Replication lists with filters (result, schedule, server, destination, group). Start, stop, unlock, resume failed VMs, clone and remove from the row.
* Job page: run chart, run history with the log of each run, the job's settings and its VMs.
* Job editor in the browser for Backup, Migration and Replication jobs, with the same rules and warnings as the desktop wizards: General, Machines, Destination, Compression, Retention, Tasks, Email and Advanced tabs, and a retention timeline.
* Schedules: every schedule in plain words with its last result and next run. Add, edit, pause, remove and Run now. Timeline: every run of the last day to three months and what is due next.
* Restore: bring a backup back as a new VM on a Xen server.
* Extract: open a backup in the browser and look inside its disks, volumes and folders. Download files or folders (a folder or several items come as a zip), or save them to a folder on the server. A whole disk is saved as a VHD. Works with .xva, .xackup, .x2m and .xva.gz backups, including password protected ones. Needs the Elite or Xackup Server license. Differential (.xdiff) backups cannot be opened here.
* Job page: a run that was aborted is marked Aborted, and can be deleted from the run history together with its log.
* Settings, Advanced: Browse for the work folder. On Linux the folder pickers can now go up to the root folder.
* Benchmarks: transfer rate, size and duration per VM and per job, with compare and CSV export.
* Configuration: saved servers (with a network scan to find hosts), locations, email defaults, mount commands and advanced settings. Import and export jobs, servers and locations as a bundle or through Xackup Cloud.
* Email: a job can use the default mail server from Settings (server, port, SSL, user, password and from address). Change it once in Settings and every job that uses it follows. Jobs that already have their own mail server keep it.
* Fixed the web page freezing while a job was starting, for example when its server could not be reached. Starting a job no longer holds up anything else you click.
* Job editor redesigned: one list of machines with status, a steady layout where dependent options dim instead of appearing and disappearing, and clearer Email, Retention and Compression sections.
* Job lists remember which groups you collapsed, per page, in your browser.
* A job left locked by an editor that was open when the server stopped is unlocked at startup.
* Fixed a Saved Server added in Settings not getting an ID until Xackup restarted. A job created against it then failed to start with "configured to use a Saved Server that no longer exists". Jobs already affected need to be opened with Edit, the server selected again, and saved.
* Utilities: a Xen explorer for browsing everything a server holds, and Clean Up, which runs in the background.
* System: license activation, About and health checks, the server log, and the anonymous community transfer statistics.
* Faster SMB backups (about 10 times) from full-size buffered writes, a watchdog for stalled transfers, and a timing line with a plain tip after every transfer.
* Linux and Synology: jobs run on Linux with remote CIFS and NFS locations. Jobs imported from Windows that use a \server\share path are refused on Linux with a clear message, so give them a Linux location.
* Desktop app (3.x): modern look (Fluent Light) with outcome bars. It reconnects by itself when the server restarts.
* License: only a valid Xackup Server license lets the web page change jobs, schedules and settings. With any other license, or none, the web page is read only: running jobs, existing schedules, start and stop, and restores still work. A Xackup Server license also unlocks the desktop app with every Elite feature.
* Installer: the Windows installer is PowerShell and replaces the MSI. It removes an earlier Xackup 2.x install first and keeps its data.
* Web page: a Blueprint theme with a light and dark toggle. The completion email is HTML and includes the job log.
* Fixed the first save in Settings on a fresh install failing. It now creates the settings file.
* Fixed saving a job in the editor without changing it storing the default mail server choice.
* Fixed Saved Servers and Locations from an older install having no Id. They are repaired at startup.
* Installer: upgrades can back up your data first (-Backup, or asked when run interactively; the default is no).
* Desktop app (3.x): the themes come from the shared Fungusware themes package, with taller list headers and themed focused buttons.
* The version number (3.YY.MMDD.HHMM) shows at the bottom of the menu and on System > About, which now has an Updates panel with Check for updates.
* Update now: a Windows server installed in the default folder offers Operators this button when a newer release exists. It does not start while a job is running. Other Windows and Linux installs show the command to run, and Synology updates through Package Center.
* Desktop app: fixed a crash when adding a new server, which also affected other screens with Browse buttons.
* Desktop app: fixed text boxes and drop-down lists that were too tall, which left screens crowded and cut off some controls. New Server, Extract and Job Details have a new tab style with a border around each page.
* Desktop app: it now always uses one theme, Fluent Light. The Theme menu has been removed.
* Desktop app: fixed cut off and overlapping items, including Remove under Saved Hypervisors, the Xackup Log File button, a Migration option description and the text under the snapshot state list. Corrected several spelling mistakes.

###### Version 2.12.x.0 (Early Access)

* Fix: restoring a differential backup from a share failed when the folder in Path started with a backslash, as it can after using Browse. Xackup looked for the file on the C: drive. (2.12.24.0)
* New: Restore Jobs Database can import job backups made by old 2.x versions (backup-xackup-jobs.json): choose All files. Servers and backup locations come with them; schedules do not. (2.12.23.0)
* The File menu item Web Portal is now Xackup Server and opens the server's web page. Xackup Server, the whole of Xackup managed from a browser, is coming; see the Xackup Server section of the README for the preview.
* A short note in the bottom bar says Xackup Server is coming. Click Hide to remove it for good.

* Fixed differential replication to XCP-ng 8.3 failing with VDI_IO_ERROR when sending a delta. Deltas are now measured before they are sent.
* Fixed differential replication reporting complete before every disk had finished copying.
* The Use Temporary files option is now on the Retention and Differentials tab of the replication wizard, and the Options tab is no longer hidden when differentials are on.
* Export / Import speed improvements (upto 4x on high latency connections)
* Fixed some Saved Location editing bugs.
* Fixed a Saved Server added in Settings not getting an ID until Xackup was restarted. A job created against it then failed to start with "configured to use a Saved Server that no longer exists" after the restart. Jobs already affected need to be opened with Edit, the server selected again, and saved.
* Added Main Toolbar Refresh buton added.
* Fixed UI layout in Job Info Panels
* Fixes for Licence Check in Wizards.
• Numerous fixes to address UI layout issues. This will be on going.
•	Job processing and queue handling updates for more dependable background task execution.
•	Logging improvements for VM-related activity to make diagnostics and support easier.
•	Additional fix for a potential mapping issue to improve stability in edge cases.
* Allow exporting to Xackup Cloud.
* Increased Export speeds
* Simplified Xackup Logs
* Quality release. Many usability and functional changes. Especially on new installs.
* Bundled settings exporting / importing for JObs, Servers and Locations.
* Fixed Error when checking Product version.

###### Version 2.11.x.0 (Stable)

* Fixed differential replication to XCP-ng 8.3 failing with VDI_IO_ERROR when sending a delta. Deltas are now measured before they are sent.
* Fixed differential replication reporting complete before every disk had finished copying.
* The Use Temporary files option is now on the Retention and Differentials tab of the replication wizard, and the Options tab is no longer hidden when differentials are on.
* Fixed some Saved Location editing bugs.
* Fixed UI layout in Job Info Panels
* Fixes for Licence Check in Wizards.
• Numerous fixes to address UI layout issues. This will be on going.
•	Job processing and queue handling updates for more dependable background task execution.
•	Logging improvements for VM-related activity to make diagnostics and support easier.
•	Additional fix for a potential mapping issue to improve stability in edge cases.
* Allow exporting to Xackup Cloud.
* Increased Export speeds
* Simplified Xackup Logs
* Quality release. Many usability and functional changes. Especially on new installs.
* Fixed Error when checking Product version.
* Restore from SSH fixes.
* New Charting displays.
* AI Log analysis -- if that helps anyone.
* Job Panel completed

###### Version 2.10.x.0 (Depricated)

* Introduce the Job Info Panel
* Fixed Retention issue with some Date Formats.
* Major UI Overhaul.
* Saved Server nomalization.
* Restore from SSH fixes.
* General Usability enhancements.

###### Version 2.8.5.0 (Stable)

* Move into the Stable channel.

###### Version 2.8.4.0 (Early Access)

* Alternate way to auto discover restore file types.
* Fix Web Portal interactivity.

###### Version 2.8.2.0 (Early Access)

* Fixes for Extraction and Restore operations with Password Protected Backups
* Support for 'blank' Compression password on Restore.

###### Version 2.8.0.1 (Early Access)

* Fixed incorrect .NET 8 Bitness in installer.
* Switching to .NET 8

###### Version 2.6.9.0 (Stable)

* Fixes for Extraction and Restore operations with Password Protected Backups
* Support for 'blank' Compression password on Restore.

###### Version 2.6.7.1 (Stable)

* New format for saving Pre and Post Tasks.
* Move to Stable Channel.
* Possible fix for 'Humanizer' error in some locales.

###### Version 2.6.6.0 (Early Access)

* Allows logging of Pre and Post Tasks during testing and Job execution.

###### Version 2.6.5.0 (Early Access)

* Fix issue with missing SSHHost when browsing for a Local Location
* Improved messages when API errors occur.

###### Version 2.6.3.0 (Early Access)

* User friendly messages when API errors occur.
* Removed equirement for a 'Saved Location' on Restore.

###### Version 2.6.2.0 (Early Access)

* Added feature to use a password on Client compressed backups.
* Fixed crash when trying to determine host information if no hosts were found.

###### Version 2.5.32.0 (Stable)

* Fix issue with missing SSHHost when browsing for a Local Location
* Improved messages when API errors occur.

###### Version 2.5.30.0 (Stable)

* User friendly messages when API errors occur.
* Removed equirement for a 'Saved Location' on Restore.

###### Version 2.5.29.0 (Stable)

* Fix for adding new Saved Locations.
* Fixed crash when trying to determine host information if no host were found.
* Added resilient connections for older XenServers.
* Added custom mount commands per Saved Location for Backup and Restore.
* Fixed UI feedback and progress reporting during Restore operations.
* Fixes for browsing and testing CIFS/NFS and other Linux Mounts
* Remote support Updates.
* Fixes for access to Scheduling.
* UI fixes for Server details showing VERY large image.
* Revised Details Veiwer.
* UI Clean Ups.
* Fixed deleting Jobs causing error.
* Changed default Location when adding Saved Locations or Browsing for destinations.
* Detect and Log when a Job fails to load correctly.
* Modified the way Pre and Post Tasks are launched. Console windows should now be visible again.
* Brand new Scheduling system. Moves away from Windows Task Scheduler.
* Backend improvements to Xackup Server and API

###### Version 2.4.27.0 (Stable Release)

* Remote support Updates.
* Changed default Location when adding Saved Locations or Browsing for destinations.
* Detect and Log when a Job fails to load correctly.
* Modified the way Pre and Post Tasks are launched. Console windows should now be visible again.
* Fixed: Messed up Location Browsing and Saved Location screens.
* Fixed: Chained Jobs settings error.
* Fixed: Missing dependencies causing start up to fail.
* Fixed: UI Layout bugs
* Fixed: Backup error claiming the API was not running.
* **Added ability to backup Snapshots.**
* Fixed: Snapshot only Backups no longer require a saved Location.
* Fixed: Restore logic to simplify configuration.
* GUI refactor for Saved Locations and Restoration.
* GUI actually launches now :).
* Fixed Licensing URL for HTTPS.
* Added extra SSH Connection error handling.
* Fixed UI bug that caused ‘Weekly Schedule’ to disappear.
* Fixed: VMs with ‘:’ in name were failing.
* Fixed: Placer holder context menu did not work.
* Console Formatting for % fixed.

###### Version 2.3.26

* Fixed issue with Invalid run history items causing Job not to load from the Server.

###### Version 2.3.23

* Fixed: Snapshot only Backups no longer require a saved Location.
* Fixed: Restore logic to simplify configuration.
* Fixed: VMs with ‘:’ in name were failing.
* Fixed: Placer holder context menu did not work.
* Fixed: Create Job UI startup crash.

###### Version 2.3.16

* Fixed Licensing URL for HTTPS.
* Fixed UI bug that caused ‘Weekly Schedule’ to disappear.
* Released to Stable.
* Fixed issues with Replications always failing.
* Fixed long UI update delay when running jobs inside the main UI.
* Saved Locations now serves as the defining point for all ‘Destinations’ – Quite a big change 🙂
* Changes to the execution of Chained Jobs to be more ‘Contained’
* Fixed ‘bitness’ of Job Runner,  which causing x86 systems to fail.
* UI Updates to the Hypervoisor Explorer.
* Changed Service API Architecture for better job management.
* One or two fixes to the Restore UI
* Ability to ‘chain’ jobs using the ‘Pre’, ‘Post’ Tasks feature. This lets you launch one job after another should it be required.
* **MORE** UI fixes, Clean Up
* Codebase reworked to allow for future modernization.
* Fixes for some situations where delta files were not exporting fully.
* Overhaul of the ‘Extract’ interface to make things simpler and more efficient. Now, more types of backups can be opened  XVA (inc GZip / ZStd) and Xackup compressed files.
* Added ability to the Clean-Up tools to find ‘zombie’ VDIs. i.e Those that are plugged to the Comtrol Domain.
* Fixed problem when trying to Extract files from a backup that was created with ZSTD compression (i.e XCP-ng 8.1 etc)

###### Version 2.2.5 (Stable Release)

* Fixed a number of UI bugs
* Resolved crash when testing Email configuration.
* Shutdown message improvements for clarity.
* Fix for browsing ‘Restore’ locations that was causing a serious crash.
* A number of bug fixes for Differential Replications
* Better command of ‘Temporary Files’ fallback when doing direct transfers.
* Custom Temporary File location.
* BIG internal changes that hopefully you won’t even notice 🙂
* More reliable (maybe faster) XenServer controlled backups etc. Feedback would be appreciated. This is likely to fix many of the stuck or randomly failing Jobs of this type.

###### Version 2.1.123

* 2.1.123 – Automatic fall back when delta VDI cannot be transferred correctly.
* 2.1.123 – Fixes for errors during Network Mapping in UI and Processing time
* 2.1.123 – Improved (possibly) NFS/CIFS handling.
* 2.1.122 – Fix for crash on Migration screen, ugh!
* 2.1.121 – Added auto forcing new Master snapshots when VM has different configuration i.e New or Changed Disk sizes.
* 2.1.121 – Fixed issue where opening settings may cause a crash.
* 2.1.120 – Fixed some ‘Template’ issues on Replication
* 2.1.120 – Fixed some Job editing and creation bugs with Saved Servers.
* 2.1.19 – ALPHA of Xackup Landscape, this wont do much right now, but some items have shown up in the UI.
* 2.1.19 – XenExplorer added to allow in-depth navigation of your Hypervisor infrastructure. Aimed at the more technical people needing specific information.
* 2.1.19 – Fixed ‘Auto Abort’ which was not meant to be activated just yet.
* 2.1.19 – Improved Clean-Up Wizard to search for orphaned VDI’s and stuck Tasks.

###### Version 2.1.117

* 2.1.117 – Extra fixes for release.
* 2.1.116 – A few changes to the Details Viewer.
* 2.1.115 – Many minor fixes and optimisations.
* 2.1.115 – Added a monitoring process to check for stalled transfers. Currently can only detect, soon can Abort stuck jobs.
* 2.1.115 – Reorganised the ‘Clean Up Wizard’ to enhance usability.
* 2.1.115 – Removed Job database causing corruption in a number of cases
* 2.11.13 – Reintroduced requirement to Run As Administrator to fix Scheduling issues.
* 2.1.112 – Fixed an issue with Wizards updating asynchronously
* 2.2.112 – Fixed an issue where Schedules were being removed instead of Paused.
* 2.1.111 – Fixed a few UI update issues when Jobs finished
* 2.1.111 – Added longer connection Timeouts and shorter Keep Alive duration the the SSH Connections

###### Version 2.1.109

* 2.1.109 – Reverted Job database upgrade due to loading issues.
* 2.1.107 – Fixed an error loading older Job Statuses
* 2.1.106 – Fixed an error during Restore Jobs.
* 2.1.105 – Fixed an issue where there was contention for Log File access.
* 2.1.104 – Enabled legacy SSL3 to connect to older XenServers.
* 2.1.103 – Log screen updates correctly when monitoring Job interactively.
* 2.1.102 – Fixed regression causing the Task Scheduler to fail to launch jobs.
* 2.1.101 – General fixes for Cleaning VDI / VMs when Jobs failed to complete.
* 2.1.101 – “Resume failed Job” option which can run a job and only run the failed/aborted VMs in that Job.
* 2.1.101 – General QA and UI fixes.
* 2.1.99 – Improved ‘Extraction’ utility with Linux based backups.
* 2.1.98 – Added SSH Private Key Authentication options
* 2.1.97 – Loss of Virtual machine selection on loading Job wizards is fixed.
* 2.1.96 – Retry mechanism will attempt to process failed VMs up to 3 times
* 2.1.96 – Redesigned Jobs wizards to be more robust.
* 2.1.96 – Better detection when a Pool Master changes.
* 2.1.95 – New method to detect Restored VMs as some XenServer are not returning Refs as desired.
* 2.1.93 – Fixed browsing UI in NFS / CIFS / SR etc.
* 2.1.93 – Minor UI fixes and updates.
* 2.1.93 – Fixed possible error when restoring True Differentials.
* 2.1.92 – Cleaned restoration process logging.
* 2.1.91 – Fixed an issue where screen did update when ‘Monitoring’ a job.
* 2.1.91 – Simplified logging. All file based and can be tailed using external tools.
* 2.1.89 – Resolved some messy issues with XenServer 8.0. True Differentials will require a temporary file to be created on the Xackup server, until further notice.
* 2.1.89 – Fixed a bug where CIFS credentials were not being passed correctly.
* 2.1.88 – Better detection of Restored / Migrated VMs when a Xen Task gets stuck in Pending mode.
* 2.1.87 – Tasks ending with Success or Pending will be successful thus allowing the Xackup jobs to complete more robustly.
* 2.1.85 – Fixed an issue where settings would not be reloaded correctly by the Xakup Job API Service.

###### Version 2.1.84

* 2.1.84 – Fixed a nasty issue where XenServer controlled backups might end up in the wrong location.
* 2.1.84 – Change SFTP routines to avoid possible connection timeout.
* 2.1.82 – Allowed Xackup API to run as a console app if the Service is not available.
* 2.1.80 – Fixed a number of issues with Replication where Tasks causing failures.
* 2.1.79 – Fixed Fatal Error when attempting to clean a XenServer Managed backup location that has never be created before.
* 2.1.78 – Removed multi-retry on failed jobs until a better solution can be found.
* 2.1.78 – Final job status will be correct on failures.
* 2.1.78 – Fixed issues while trying to find Backup files to restore. This was causing a lot of confusion.
* 2.1.76 – Repackaged installer to avoid issues on older Operating Systems.
* 2.1.75 – Warning status wont cause Job to be retried.

###### Version 2.1.74 (BETA)

* 2.1.73 – Improved status reporting of ‘Retry’ failed VM feature.
* 2.1.73 – Added automatic retry feature to VM Processing if it fails.
* 2.1.73 – Minor UI fixes for layout issues.
* 2.1.72 – Weird deployment issue should be solved.
* 2.1.70 – Fixed the _No Host with Address =_ error.
* 2.1.68 – Fixed confusing use of Saved Locations in Job wizards.
* 2.1.67 – Fixed bug where the Extract Wizard could not be closed.
* 2.1.66 – Fixed a bug stopping new Saved Locations to be added.
* 2.1.65 – Changed Job Server to run as Network Service.
* 2.1.64 – Fixed a bug causing “Input string was not in a correct format” when using XenServer and not XCP-ng
* 2.1.63 – Added ‘Check All’ ,’Check Node’ and ‘Toggle’ when selecting VMs to process
* 2.1.62 – Better Job Server implementation.
* 2.1.62 – Restored concurrent VM processing.
* 2.1.61 – Added ability to search Logs in Job Details view
* 2.1.60 – Fixed ‘Monitor’ option restoring Processed VMs
* 2.1.60 – No more concurrent VM processing. This lead to many XenServer related issues.
* 2.1.59 – Better handling of the mysterious ‘**HANDLE_INVALID – task**‘ error that some people are dealing with.
* 2.1.58 – Made cancelling XenServer controlled Jobs more reliable
* 2.1.58 – Fixed bug with Migrations / Replications failing
* 2.1.57 – Fixed error popup when creating new Jobs
* 2.1.57 – Fixed loss of Saved password for Saved Servers
* 2.1.56 – Various UI fixes in new Non-Linear Wizards
* 2.1.56 – Jobs now run in a separate process, enabling the main UI to be closed and Jobs will keep running. Allows viewing and control of Scheduled Tasks also.
* 2.1.54 – Added Non-Linear Job Wizards (Please do help us test these).
* 2.1.54 – Improvements to Dynamic Filter.
* 2.1.53 – Fixed some Path selection issues in the SSH Folder browser for Restores and Backups.

###### Version 2.1.52

* 2.1.52 – Simplified ‘Location’ setup as some people were still experiencing issues with paths changing.
* 2.1.50 – Fixed issue with ‘Invalid Interval’ error when setting some types of Schedule.
* 2.1.49 – Fixed issue where the Backup path might change unexpectedly when stepping through the Jobs Wizard.
* 2.1.48 – Added clean up for old .processing file. Processing files older than a week will be automatically deleted when a Job runs.
* 2.1.48 – Fixed missing Weekly / Monthly Scheduling UI
* 2.1.47 – Fixed issue where restored VMs could not be started without a “Toolstack Reset”.  Thanks for the tip! You know who you are.

###### Version 2.1.46

* 2.1.46 – Fixed an issue caused a crash when a Username or Password was empty for Email settings.
* 2.1.45 – Added customisation to ‘_Mount’_ commands as it appears more flexibility was required.
* 2.1.45 – Fixed setting of Primary and Secondary default Email addresses.
* 2.1.44 – Rebuilt installer with .NET 4.6.1 support.
* 2.1.43 – Experimenting with Gantt Charts to view Backup / Replication Jobs on a timeline. Useful for detecting overlapping Jobs.
* 2.1.43 – Change to internal architecture.
* 2.1.43 – Latest XenServer API.
* 2.1.43 – Added ‘ntlmv2’ to the CIFS mounting commands.

###### Version 2.1.42

* 2.1.42 – Removed MAC Address preservation on Restore as it rarely works as expected.
* 2.1.42 – Added ability to create and restore Job database backups. Also, old Jobs database backup reminder on shutdown.
* 2.1.42 – More tweaks to the application settings system.
* 2.1.40 – Fixed error when trying to connect to the Fungusware Licensing Server that appeared in 2.1.37
* 2.1.37 – Fixed a critical error removing snapshots in Snapshot only Backups.
* 2.1.37 – **Changed the Application Settings storage method AGAIN ! You MIGHT lose some settings like ‘Saved Servers’ but NOT your Jobs.**
* 2.1.36 – Reworked Email code to hopefully avoid missed ‘Job Completion’ emails.
* 2.1.36 – Changed code to avoid possible left over snapshot VDI chains in some circumstances.
* 2.1.35 – XenServer controlled Exports now support ignoring invalid SSL Certificates on the XenServer.
* 2.1.34 – **Changed the Application Settings storage method to make it more reliable — You will unfortunately lose some settings like ‘Saved Servers’ but NOT your Jobs.**
* 2.1.34 – Fixed failure to restore Backups using the old “xdiff” format.
* 2.1.34 – Added ‘Saved Locations’ so that backup locations can be predefined making it easier to use the same Location across Jobs.
* 2.1.34 – Unstable restores, on Large VMs, similar to below.

###### Version 2.1.32

* 2.1.32 – Unstable transfers on large VM when using a standard backup. If you we’re getting Crashes or Hung Transfers this will likely fix it.
* 2.1.30 – Fixed an issue where connecting to a server using port 443 would fail with no workaround
* 2.1.30 – Fixed an issue in TruDiff where transfer where not using the HTTPS protocol when port 443 was specified.
* 2.1.29 – New Console for running unattended Tasks, the standard windows Console could freeze unexpectedly.
* 2.1.29 – Improved loading/saving of Jobs.
* 2.1.29 – Changed to run with Administrative privileges to avoid any confusion of over crating Scheduled Tasks.
* 2.1.28 – Fixed issue where SSH credentials might not be updated correctly causing connection failure when running, but NOT during connection Testing.
* 2.1.28 – Minor UI Tweaks
* 2.1.24 – Totally new Logging system, fault tracking and support more streamlined
* 2.1.24 – Better handling of Email failures
* 2.1.24 – Introduction of the ‘Clean Up’ Wizard which can help remove unwanted or leftover Snapshots created by Xackup.

###### Version 2.1.22

* Fixes to UI for concurrent Backups
* Improved License sharing for non-Admin users.
* Fixed potential Freeze when sending Emails
* Re-Added Pre and Post tasks.

###### Version 2.1.20

* Added support for concurrent Backups/Migrations/Replications to increase Network Utilisation
* UI Changes to simplify layout and support Concurrent Backups/Migrations/Replications
* Non-Differential Replications will now be created as VMs not Templates
* Various Bug Fixes
* Initial tests on XCP-ng passed.

###### Version 2.1.19

* Fixed possible errors when trying to mount SR, Mounts or NFS Shares.
* Fixes for the troubled 2.1.17 build.

###### Version 2.1.16

* Fixed Retention setup in Snapshot only mode
* Fixed Monthly Scheduling drop downs
* Jobs are stored centrally to fix concurrency issues.
* Fixed error where Restores might fail.

###### Version 2.1.11

* Elevated to Early Access

###### Version 2.1.10 (BETA)

* Reworked Data Transfer engine.
* **True Differential Backup.**
* **True Differential Replication.**
* Fixed Job Import issues.
* 2.1.3 : Fixed Backup Sub Location issues.
* 2.1.3 : Fixed issues caused by failing Restorations.
* 2.1.3 : Monthly Scheduling.
* 2.1.4 : Advanced Filtering. Name , Description, State, Tags, Negative Filters.
* 2.1.5 : Fixed failing connections to servers using Ports other than 80
* 2.1.5 : Reintroduced HTTPS Connections (oops)
* 2.1.5 : Reintroduced old style differentials as ‘Deduplication’ feature. Some of you really liked it!
* 2.1.6 : Enhancements to charts.
* 2.1.6 : Fixed ‘Repeat for’ functionality in Schedules.
* 2.1.8 : Added viewer for Release Notes.
* 2.1.8 : Fixed possible server disconnection when Backups ran for an extended period of time.
* 2.1.9 : Fixed Replication failure issues. DUH!
* 2.1.10 : **Fixed DUPLICATE_VM when using the Preserve MAC address options.**
* 2.1.11 : Fixed issue with VMs with ‘.’ in the names.

###### Version 2.0.22

* API support for XenServer 7.2
* Added ‘Domain’ option for connecting to mounted locations. Fixes lots of log in issues for XenServer controlled backups
* Fixed processing information when backing up to the mounted locations.
* Fixed scheduled tasks that failed to run after upgrading to v2.0
* Resolved a situation that caused processing runs to become stuck after failing, meaning the fallback methods of processing could not run.
* Added UNC Credentials for Windows shares to avoid permissions issues.
* Fixed mounting of shared locations where domain credentials were required.
* Experimental version of Xackup Server is now mostly functional.

###### Version 2.0.19

* Added an option to change the Preferred transfer method in Migrations to accounts for error occurring in XenServer 6.5 installs.
* Added some tweaks to clean up the UI.

###### Version 2.0.16

* When Restoring, Fixed issue where a VM was started before its NICs were set, causing an confusing error message.
* Simplified connecting to servers
* Fixed handling of XenServer’s self signed certificate to allow proper HTTPS connections.
* Reworked Migration logic to provide a smoother experience.

###### Version 2.0.13

* Reworked the Migration processing logic for better operation when running Migrations on the same server.
* Removed the need for choosing a transfer method. Xackup will try the optimal method and fallback if it does not work.
* Improved Restore functionality
* Improved Naming methods for Restores and Migration
* Fixed ‘Pending’ tasks in XenServer when performing Snapshot only backups.
* Removed XenServer clean up routines as they cause numerous issues.
* JobÂ History and Logging improved and always enabled.
* UI Changes.
* **CreateÂ VHD files from backups for mounting in Windows.**
* Extract single/ multiple Files and Folders from a Backup.
* Fix missing Log data after processing completes. (Sorry missed that one from the RC)

###### Version 2.0.10 / 1.1.15

* Fix issue where Xackup refused to use the Secure HTTP Port for Testing and Job configuration.

###### Version 2.0.9

* Fixed running of multiple Jobs that used mounted locations.
* Changed Snapshot settings to enable higher VM access. Not taking a Snapshot is now an option feature.

###### Version 2.0.8

* Implemented Licensing via Proxy Server.
* Fixed errors due to ‘Task Reference Missing or Deleted’.
* 90% new Icons in UI.
* Various minor bug fixes.

###### Version 2.0.6

* Total architecture change to allow for FUTURE Client-Server configuration, API access and Remote management of Jobs.
* Better Job result tracking. XenServer will now determine if the job encountered an error, rather than level data transfer. See 1.1.7 Notes.
* Clearer Licensing information.
* Better ‘Saved Server’ configuration.
* General Bug fixes.

* * *
