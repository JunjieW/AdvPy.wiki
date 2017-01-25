# Environment Setup
1. Python 3.5 is required.
2. Anaconda 3 on Windows: 
3. Class based on swcarpentry: 

# Intro to Shell & Basic Commands
1. Download a set of data for practice: http://swcarpentry.github.io/shell-novice/setup/
2. 

# Assignments 
1. Sort content of file, specifying the key. Remember you need to specify where sort keys start and where they end, otherwise (as in when you use -k9 instead of -k9,9) they end at the end of the line.
``` bash
# http://unix.stackexchange.com/a/78926
$ sort -t '\t' -k9,9 -k14,14 -k16,16n
```

2. date & pipline & redirect
```bash
# show current date and time
$ echo date 

# print text on screen
$ echo 'some_text_in_single_quote'

# redirect text to a text file (append to the end of the file)
$ echo 'some_text_in_single_quote' >> <path_to_a_file>
```

2. Loop