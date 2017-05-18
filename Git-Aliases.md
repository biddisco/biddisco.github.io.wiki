```
[alias]
         st = status
         wc = whatchanged
         dn = diff --name-only
         df = diff
         dt = difftool
         dp = diff --no-ext-diff
         ds = diff --stat -w
         fa = fetch --all
         br = branch
         ba = "!git branch -a | sed 's/remotes\\///g'"
         bs = branch -v -v
         rs = remote show
         ci = commit
         cp = cherry-pick
         co = checkout
         ce = commit --allow-empty-message -m ''
         lo = !echo $(git branch | sed s/*//g) | gitk
         mb = merge-base
         unadd = reset HEAD --
         la = "!git config -l | grep alias | cut -c 7- | sort"
         l5 = log -5
         l1 = log --pretty=oneline
         ll = log --pretty=format:'%h %<(35)%an %s'
         lx = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %<(65,trunc)%s %Cgreen(%ar) %C(bold blue)<%an>%Creset' --abbrev-commit
         lp = log -p
         who = "!sh -c 'git log -i -1 --pretty=\"format:%an <%ae>\n\" --author=\"$1\"' -"
         what = show -s --pretty='tformat:%h (%s, %ad)' --date=short
         addnw = "!sh -c 'git diff -U1 --patch -w --no-color \"$@\" | git apply --cached --ignore-space-change --ignore-whitespace' -"
         pnw = "!sh -c 'git diff -U1 --patch -w --no-color \"$@\" "
 
         k = !gitk
         kl = !gitk --argscmd='git for-each-ref --format=\"%(refname)\" refs/heads refs/tags'
         ka = !gitk --all
         rebc = rebase --continue
         reba = rebase --abort
```