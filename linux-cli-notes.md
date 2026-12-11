# Linux CLI Notes

My notes from working in the terminal for CIS 350. Most of this was over SSH so I had to get used to doing everything without a GUI lol.

## Basic navigation / file stuff

- `ls -la`  -  list everything including hidden files, with permissions and sizes
- `pwd`  -  print where you are
- `cd ~`  -  go home
- `mkdir -p path/to/dir`  -  make nested directories
- `cp -r`  -  copy a directory recursively
- `mv`  -  move or rename
- `rm -r`  -  delete a directory (careful with this one)

## File permissions

Permissions show up like `rwxr-xr--` which is owner/group/others.

- `r` = read (4), `w` = write (2), `x` = execute (1)
- `chmod 755 file`  -  owner can do everything, group and others can read and execute
- `chmod 644 file`  -  owner read/write, everyone else read only
- `chmod u+x script.sh`  -  add execute for the owner

umask sets the default permissions for new files. It's like a filter:
- `umask 022` means new files get 644 (666 - 022) and new dirs get 755 (777 - 022)
- `umask 077` is more restrictive  -  only the owner gets access

## Grep

`grep` searches for patterns in files. Used this a ton.

- `grep "word" file.txt`  -  basic search
- `grep -i "word" file.txt`  -  case insensitive
- `grep -r "word" /path/`  -  search recursively through directories
- `grep -c "word" file.txt`  -  count matches
- `grep -v "word" file.txt`  -  show lines that DON'T match (invert)

## Pipes and chaining

Ok this is where it gets cool. You chain commands together with `|` (pipe) and the output of one becomes the input of the next.

- `cat file.txt | sort`  -  sort the lines
- `cat file.txt | sort | uniq`  -  sort and remove duplicates
- `cat file.txt | grep "error" | wc -l`  -  count how many lines have "error"
- `cat /etc/passwd | cut -d: -f1`  -  pull out just the usernames (field 1, colon delimiter)

### cut

- `cut -d',' -f2 file.csv`  -  grab the second column from a CSV
- `cut -d: -f1,3`  -  grab fields 1 and 3

### tr

- `echo "HELLO" | tr 'A-Z' 'a-z'`  -  lowercase everything
- `cat file | tr -d ' '`  -  delete all spaces
- `cat file | tr -s ' '`  -  squeeze repeated spaces into one

### sort

- `sort file.txt`  -  alphabetical
- `sort -n file.txt`  -  numeric sort
- `sort -r file.txt`  -  reverse
- `sort -t',' -k2 file.csv`  -  sort by second column in a CSV

## Redirects

- `command > file.txt`  -  send output to a file (overwrites)
- `command >> file.txt`  -  append to a file
- `command 2> errors.txt`  -  redirect just error messages
- `command > output.txt 2>&1`  -  send both stdout and stderr to same file

## Useful combos I actually used

Finding the top 5 most common entries in a log:
```
cat log.txt | sort | uniq -c | sort -rn | head -5
```

Searching for failed logins (took me a while to get this one right):
```
grep "Failed" auth.log | cut -d' ' -f9 | sort | uniq -c | sort -rn
```

List only directories:
```
ls -la | grep "^d"
```

honestly once pipes clicked for me everything about Linux made way more sense
