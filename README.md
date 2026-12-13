# Setup
Personal environment and setup scripts and configuration

This repository contains personal shell and PowerShell setup files. Review the scripts before running them: `setup.sh` changes your shell startup file, configures Git credentials, and clones repositories into your home directory.

## First use

On a Unix-like shell, clone the repository and review the setup script:

```sh
git clone https://github.com/balukarthik/Setup.git
cd Setup
less setup.sh
```

`env.sh` sets the repository paths and GitHub username used by `setup.sh`. The setup script also clones the `Scripts`, `Notes`, and `Lists` repositories, so it expects those repositories to be accessible to your GitHub account. It is specific to the author's environment and may need edits before use on another machine.

Run it only after reviewing the commands and updating the paths and account settings for your machine:

```sh
bash setup.sh
```

The PowerShell files provide separate Windows setup and sync commands. See `setup.ps1` and `sync-all.ps1` before running them.

## Files & Directories

### .vimrc
Vim init file

### .vim
Vim configuration files 

### setup.sh
First shell script to run when on a new machine or account. Sets up environment, bashrc etc. 

### env.sh
Export commands for all personal environment variables


