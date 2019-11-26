```ini
[alias]
# shortcut to show current status                                                                                                                                                                                  
        st = status                                                                                                                                                                                                
# show log, but also show file names changed                                                                                                                                                                       
        wc = whatchanged                                                                                                                                                                                           
# show only the names of files that are different between two commits                                                                                                                                              
        dn = diff --name-only                                                                                                                                                                                      
# show the diff in patch format                                                                                                                                                                                    
        df = diff                                                                                                                                                                                                  
# show the diffs in GUI difftool (assumes difftool configured)                                                                                                                                                     
        dt  = difftool                                                                                                                                                                                             
        dts = difftool --staged                                                                                                                                                                                    
# show diff in patch format (same as df actually)                                                                                                                                                                  
        dp = diff --no-ext-diff                                                                                                                                                                                    
# show diff stats, lines changed etc                                                                                                                                                                               
        ds = diff --stat -w                                                                                                                                                                                        
# fetch from origin                                                                                                                                                                                                
        fo = fetch origin                                                                                                                                                                                          
# fetch from all remote repos                                                                                                                                                                                      
        fa = fetch --all                                                                                                                                                                                           
# list local branches                                                                                                                                                                                              
        br = branch                                                                                                                                                                                                
# list all branches including remote ones                                                                                                                                                                          
        ba = "!git branch -a | sed 's/remotes\\///g'"                                                                                                                                                              
# show status of all local branches (most recent commit etc)                                                                                                                                                       
        bs = branch -v -v                                                                                                                                                                                          
# show last commit date/time for all local branches and sort by most recently modified                                                                                                                             
        bd  = "!git for-each-ref --sort='-committerdate:iso8601' --format=' %(committerdate:iso8601)%09%(refname)' refs/heads"                                                                                     
        bds = "!git for-each-ref --sort='-committerdate:iso8601' --format=' %(committerdate:iso8601)%09%(refname)' refs/heads | head -n 25"                                                                        
# show last commit date/time for all branches on this repo                                                                                                                                                         
        bdr = "!git for-each-ref --sort='-committerdate:iso8601' --format=' %(committerdate:iso8601)%09%(refname)' refs/remotes/$1"                                                                                
# shortcut for commit                                                                                                                                                                                              
        ci = commit                                                                                                                                                                                                
# shortcut for cherry-pick                                                                                                                                                                                         
        cp = cherry-pick                                                                                                                                                                                           
# shortcut for checkout                                                                                                                                                                                            
        co = checkout                                                                                                                                                                                              
# commit with an empty message (do not use this normally)                                                                                                                                                          
        ce = commit --allow-empty-message -m ''                                                                                                                                                                    
# shortcut for merge base between two commits                                                                                                                                                                      
        mb = merge-base                                                                                                                                                                                            
# start the merge tool to fix conflicts                                                                                                                                                                            
        mt = mergetool                                                                                                                                                                                             
# list all these aliases out in alphabetical order                                                                                                                                                                 
        la = "!git config -l | grep alias | cut -c 7- | sort"                                                                                                                                                      
# show the last 5 commits                                                                                                                                                                                          
        l5 = log -5                                                                                                                                                                                                
# show a one line git log                                                                                                                                                                                          
        l1 = log --pretty=oneline                                                                                                                                                                                  
# show a one line log with some author info                                                                                                                                                                        
        ll = log --pretty=format:'%h %<(35)%an %s'                                                                                                                                                                 
# show a text form tree of the log in one line form                                                                                                                                                                
        lx = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %<(65,trunc)%s %Cgreen(%ar) %C(bold blue)<%an>%Creset' --abbrev-commit                                                               
# show the log, and also the patch for each commit                                                                                                                                                                 
        lp = log -p                                                                                                                                                                                                
# show last commit author                                                                                                                                                                                          
        who = "!sh -c 'git log -i -1 --pretty=\"format:%an <%ae>\n\" --author=\"$1\"' -"                                                                                                                           
# show last commit log                                                                                                                                                                                             
        what = show -s --pretty='tformat:%h (%s, %ad)' --date=short                                                                                                                                                
# add to commit, but do not add whitespace changes (awesome)                                                                                                                                                       
        addnw = "!sh -c 'git diff -U1 --patch -w --no-color \"$@\" | git apply --cached --ignore-space-change --ignore-whitespace' -"                                                                              
# show patch ignoring whitespace                                                                                                                                                                                   
        pnw = "!sh -c 'git diff -U1 --patch -w --no-color \"$@\"' "                                                                                                                                                
# show the gitk graphical tool                                                                                                                                                                                     
        k = !gitk                                                                                                                                                                                                  
# show the local branches and tags in gitk graphical tool                                                                                                                                                          
        kl = !gitk --argscmd='git for-each-ref --format=\"%(refname)\" refs/heads refs/tags'                                                                                                                       
# show only local branches in the gitk graphical tool                                                                                                                                                              
        ko = !echo $(git branch | sed s/*//g) | gitk                                                                                                                                                               
# show all branches, remote and local in gitk graphical tool                                                                                                                                                       
        ka = !gitk --all                                                                                                                                                                                           
# list the remotes, or show full info for an individual remote                                                                                                                                                     
        rs = remote show                                                                                                                                                                                           
        rsu = "!f() { git remote show $1 | grep URL; }; f"                                                                                                                                                         

        files = "!f() { git diff --name-status \"$1^\" \"$1\"; }; f"                                                                                                                                               
# shortcut for continue rebase                                                                                                                                                                                     
        rebc = rebase --continue                                                                                                                                                                                   
# shortcut for abort rebase                                                                                                                                                                                        
        reba = rebase --abort                                                                                                                                                                                      
# shortcut for skip rebase                                                                                                                                                                                         
        rebs = rebase --skip                                                                                                                                                                                       
# help for the current rebase state                                                                                                                                                                                
        rebh = "!sh -c 'C=$(cat .git/rebase-merge/stopped-sha); git wc -1 $C $C~'"                                                                                                                                 
# help for the current rebase state                                                                                                                                                                                
        rebd = "!f() { C=$(cat .git/rebase-merge/stopped-sha); git dt $C $C~ $1; }; f"
# show the remaining commits in rebase that will be next
        rebn = !cat .git/rebase-merge/git-rebase-todo
# show the rebase origin(onto)
        rebo = !cat .git/rebase-merge/onto        
# checkout a pull request by number
        pr = "!f() { git fetch $1 pull/$2/head:pull_$2; git co pull_$2; }; f"
# look in local branches for a string, using branches sorted by most recent first  
        reg = "!f() { git for-each-ref --sort='-committerdate:iso8601' --format='%09%(refname)' refs/heads | sed 's/refs\\/heads\\///' | xargs git grep $1; }; f"
        eee = !echo The string is $1;
```