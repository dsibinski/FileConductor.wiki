# Introduction
`FileConductor` should be working as a Windows Service application executing its tasks in the background. Its purpose it to be able to monitor several directories (local/remote) at a time and process the files appearing in those directories according to the rules specified.
Such tool could be very useful in any kind of integration of developed system with any external system/platform/tool- very often such integration is realized by exchanging text files in various formats. Each endpoint in this process implements a mechanism which takes such file and processes it, adding corresponding object in the destination system. System also implements the opposite mechanism, that allows to analyse data in its current database and export it into the text file, allowing system on the other side to import it later.

The purpose of `FileConductor` is only to help in transferring (`conducting`) the files between both sides. Files are sometimes transferred from local folders to other local folders, or to/from remote servers like FTP/SFTP. This document described the requirements we would like `FileConductor` to meet.

# Requirements
 1. Communication protocols supported:
* local (netbios), 
* FTP,
* SFTP,
* FTPS,
* ???

 2. Possible communication ways:
* Local - Local,
* Local - Remote,
* Remote - Local,
* Remote - Remote.

 3. Scheduling (independent from time zones/time changes):
* Interval (every x seconds, minutes, hours etc.),
* Fixed hours during the day,
* Only on particular days of the week,
* Only on particular days of the month.

 4. Files management policies supported:
* Always download all files from source catalogue,
* Download only the files which have changed since the last download.
- check how to download only modified files

 5. Actions after downloading a file: (all those should be optional/configurable):
    - execute an SQL procedure giving in the path to file downloaded (after moving to destination catalogue) 
    - do nothing,
    - delete from source catalogue,
    - change file's name in the source catalogue,
    - move the file to a different catalogue on source server,
    - do not archive downloaded files locally - each process which actually takes and processes the file should decide whether the file is archived or not - `FileConductor` only helps in transferring the files.
 6. Actions after uploading/exporting the file:
    - files exported from local catalogues should always be archived in some subcatalogue (name of the archive folder should be strictly defined?),

 7. Types of files to download/monitor:
    - matching given regex expression.

 8. Notifications/errors handling:
  - allow to send email notifications about connection errors (problem with SQL connection, with FTP/SFTP connection, filesystem actions issues etc.) - different email details should be possible to be provided for each folder watched,
  - optionally allow to send email notifications about every successful import/export process
  - use NLog for email sending - configuration in watcher's data
  - use NLog for logging all errors to files (FileHelper class wrapping NLog in the solution)

 9. Acceptance/verification tests:
  - Define set of acceptance tests scenarios the application should met,
  - Mocking the SFTP/FTP servers? Preparation of scripts uploading/downloading several files from them?

 10. GUI (Configurator):
  - for the beginning, focus only on the functionalities of the Windows Service app, without providing any graphical interface,
  - in the end, if the solution is stable, think about implementing a GUI configurator tool / installator (?).


11. Webpage - monitoring FileConductor
- webpage possible to be installed on any server, allowing to register FileConductor's instance and monitors its states, errors etc.

# Technical ideas
Each folder/pair of folders (source/destination) monitored is called `watcher`. A watcher can possess a name, source and destination folder, protocol used for communication (local/FTP/SFTP/FTPS), schedule for checking for new files, files taking policy (download all/download only new/changed etc.), email settings configuration to send alerts, database connection details with the name of the procedure to be executed in the end of processing the file etc.

There may be multiple watchers started at the same time, monitoring and processing files coming from/to various locations, both local and remote ones. The application could be a single-thread, putting the watchers' job on the tasks queue. `FileConductor` will take the first next task to execute from the tasks queue (by the schedules set on watchers) and execute it when needed. This will exclude thread-related issues.


Example 1:
Queue:
Watcher1, FolderA, 5 s
Watcher2, FoldersA, 6 s

Add watcher: Watcher3, FolderC, 2s

Queue:
Watcher3, FolderC, 2s
Watcher1, FolderA, 5 s
Watcher2, FoldersA, 6 s

Example 2:
Queue:
Watcher1, FolderC, 2s
Watcher2, FolderA, 10 s
Watcher3, FoldersA, 15s s



