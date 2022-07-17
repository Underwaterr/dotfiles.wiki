Here's where I got this from: https://www.atlassian.com/git/tutorials/dotfiles

# Setup
First make sure you've got Git installed!

Add this to the end of your `.bashrc`:
```
alias dotfiles='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'
```

Then add `.dotfiles` to a `.gitignore` in your home directory:
```
echo ".dotfiles" >> .gitignore
```

Next, clone the repo down:
```
git clone --bare https://github.com/Underwaterr/dotfiles.git $HOME/.dotfiles
```

Archive the old `.bashrc`:
```
mv .bashrc .bashrc_old
```

Finally, pull down the changes:
```
dotfiles checkout
```

# TODO
Make this a script on the internet I can run via `curl -Lks  <URL> | /bin/bash`