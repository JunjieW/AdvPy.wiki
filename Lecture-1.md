# Environment Setup
1. Python 3.5 is required.
2. Anaconda 3 on Windows: 
3. Class based on swcarpentry: 

# Intro to Shell & Basic Commands
1. Download a set of data for practice: http://swcarpentry.github.io/shell-novice/setup/
2. 

# Assignments 
``` bash
# sort content of file, specifying the key
# http://unix.stackexchange.com/a/78926
sort -t '\t' -k9,9 -k14,14 -k16,16n
(remember you need to specify where sort keys start and where they end, otherwise (as in when you use -k9 instead of -k9,9) they end at the end of the line).
```