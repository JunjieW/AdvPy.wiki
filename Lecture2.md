### Git 
* Set up Git
```bash
$ git config [--help | -h]
$ git config --global user.name <bala>
$ git config --global user.email <bala>
$ git config --global color.ui "auto"
$ git config --global core.editor <"nano -w" | "subl -n -w" | "gedit -s -w" | "emacs" | "vim"
```
* proxy set-up
```bash
$ git config --global http.proxy proxy-url
$ git config --global https.proxy proxy-url
# proxy disable
$ git config --global --unset http.proxy
$ git config --global --unset https.proxy
```
*
