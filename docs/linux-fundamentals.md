# Linux fundamentals

Use a Linux shell (or WSL) and run the commands from this repo folder. These exercises inspect or create only local practice files. No administrator privileges are needed.

## Navigate and inspect

```sh
pwd                         # current directory
ls -la                      # files, including hidden files
mkdir -p work-notes
touch work-notes/summary.txt
file work-notes/summary.txt
stat work-notes/summary.txt
```

`pwd` and `ls` help establish where you are before changing files. `file` identifies a file type; `stat` shows metadata including permissions and timestamps.

## Read and find files

```sh
printf 'Module 2 lab notes\n' > work-notes/summary.txt
cat work-notes/summary.txt
grep -n 'lab' work-notes/summary.txt
find . -maxdepth 2 -type f -print
```

`>` replaces a file's contents, while `>>` appends. Check the target path before using either. Keep `find` scoped to this repo rather than searching the whole machine.

## Permissions and identity

```sh
whoami
id
groups
ls -l work-notes/summary.txt
chmod 600 work-notes/summary.txt
ls -l work-notes/summary.txt
```

In a mode such as `rw-r-----`, the three groups are owner, group, and everyone else. `r` means read, `w` write, and `x` execute/traverse. Mode `600` gives the owner read/write access and removes access for group and others. Avoid broad permissions such as `777`.

## Processes and listening services

```sh
ps -ef | head
ss -tuln
```

`ps` lists processes. `ss -tuln` displays listening TCP/UDP sockets without resolving names. These commands are observational; don't stop unfamiliar processes as part of this exercise.

## Practice checklist

- [ ] Identify the current directory and list its contents.
- [ ] Create the notes file and explain its owner/group/other permissions.
- [ ] Set mode `600` and explain what changed.
- [ ] Find the practice file with a search limited to this repo.
- [ ] Describe one running process and one listening socket without changing either.

In the lab record, note the Linux distribution/shell used and redact account names if sharing screenshots.
