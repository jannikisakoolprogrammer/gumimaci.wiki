Welcome to the gumimaci wiki!

How it should work:
This build tool is for Ubuntu/Debian/Linux Mint and Windows 10.

The tool runs on both systems, one validates, builds, and creates releases for the Ubuntu target system; and the one for the Windows target system.

On each system, a config file needs to be provided with the following information for the tool (config.json):
- GitHub account (i.e. https://github.com/jannikisakoolprogrammer)
- GitHub access token

Additionally, the required software for the various programming languages need to be provided by the system.

Each of the repos, need to contain two files, one for Linux, the other one for Windows:  These contain the steps for the pipeline.
- Linux:  gumimaci_linux.yaml
- Windows: gumimaci_windows.yaml

Additionally, on the server-side, a simple sqlite database is required:
- table: repository

This table contains the following fields/information:
- INTEGER PRIMARY KEY AUTOINCREMENT id
- TEXT name
- TEXT description
- TEXT last_commit
- DATETIME date

Only if last_commit is different from the new last commit of the repo, is a new build triggered.
Only main branches are taken into account.


How should that yaml file look?
Well, like so:

- validate
  - tool: <name_of_tool>
  - args: <args>
  - files: <list of files, comma separated
- build:
  - tool: <name_of_tool>
  - args: <args>
  - files: <list of files, comma separated
- release:
  - name: <name_of_target_incl_placeholders>

What we need on the server side, is a scheduler, that creates entries in the table "queue":
- name of repo
- last commit

The scheduler runs every minute (for now)
