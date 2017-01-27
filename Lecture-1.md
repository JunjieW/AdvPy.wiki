# Environment Setup
1. Python 3.5 is required.
2. Anaconda 3 on Windows: 
3. Class based on swcarpentry: 

# Intro to Shell & Basic Commands
1. Download a set of data for practice: http://swcarpentry.github.io/shell-novice/setup/
2. 

# Lab 
1. pipes, diff of > (truncate) and >> (append)
2. filter and wildcards. wildcards can be very complex, but simple syntax are used often. 
3. `wc` command
4. `cut` command
5. `tail` and `head`
6. shell history 
``` bash
$ !$ # which retrieves the last word of the last command. 
$ <command> !$ # to another execute the command on the last parameter of the last command
```
1024. Milse: funny commands 
``` bash
# print type y's endlessly
$ yes 

# removes adjacent duplicated lines from its input. 
# use `sort` command to get unique for each one
$ uniq  
```


# Assignments 
* 1. Sort content of file, specifying the key. Remember you need to specify where sort keys start and where they end, otherwise (as in when you use -k9 instead of -k9,9) they end at the end of the line.
``` bash
# http://unix.stackexchange.com/a/78926
$ sort -t '\t' -k9,9 -k14,14 -k16,16n
```

* 2. date & pipline & redirect
```bash
# show current date and time
$ echo date 

# print text on screen
$ echo 'some_text_in_single_quote'

# redirect text to a text file (append to the end of the file)
$ echo 'some_text_in_single_quote' >> <path_to_a_file>

# use -e option to interpret escaped special character
$ echo -e "Hello\nworld"
```

* 3. Loop
http://swcarpentry.github.io/shell-novice/05-loop/
``` bash
for <var_name> in <a_list>
do
   # do something here
done

# for example
for filename in data_*.txt
do
   # do something here
done

# dry-run technique for simply debug shell script
# The way to check what a loop would do is to echo the commands 
# it would run instead of actually running them.


```


