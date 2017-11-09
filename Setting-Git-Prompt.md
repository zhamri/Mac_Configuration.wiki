### Go to:
* https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh
* Copy ALL

#### Create file `.git-prompt.sh`
* Paste ALL

#### Create file `.bachrc`
```bash
source ~/.git-prompt.sh
export PS1='$(__git_ps1 "(%s)") \W $ '
```
#### Create file `.bash_profile`
```bash
export CLICOLOR=1
if [ -f ~/.bashrc ]; then
 	source ~/.bashrc
fi
```