### Git 
* Set up Git
```bash
$ git config [--help | -h]
$ git config --global user.name <bala>
$ git config --global user.email <bala>
$ git config --global color.ui "auto"
$ git config --global core.editor <"nano -w" | "subl -n -w" | "gedit -s -w" | "emacs" | "vim"
```
* proxy set-up & disable
```bash
$ git config --global http.proxy proxy-url
$ git config --global https.proxy proxy-url
# disable
$ git config --global --unset http.proxy
$ git config --global --unset https.proxy
```
* Git diff
```bash
# show diff of current head with its previous commit
$ git diff
# show diff between stage and the head
$ git diff --staged
```
* Git log 
```bash
# paging when viewing logs: use n-key or space-key
# search when viewing logs: type /<word_to_search>, and pres n-key to navigate thro matches 
```
```bash
# limit log size
$ git log -<num_of_log_to_show>
# change the display mode to Oneline
$ git log --oneline 
# other useful options of git log
$ git log --oneline --graph --all --decorate
```
* Git author vs. commiter
```bash
# to see 
$ git log --format=full
# to assign
$ git commit --author="name<email@he.re>"
```
