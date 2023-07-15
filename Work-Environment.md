Current Setup
Edit code in Notepad++. Use the extension in Notepadd++ (NppFTP) to automatically update code located on the server when ever I save the file in the editor.

Visual Studio Code to edit code locally on the PC.

Git to push and pull changes to each machine.

SSH into the server to view file structure and run commands from my windows computers. ($ ssh root@\<IP\>)

[Github wiki markdown-guide](https://github.com/mattcone/markdown-guide/blob/master/_basic-syntax/line-breaks.md)

### Install ssh on Windows 7
I will need to install OpenSSH to connect to the server from Windows 7. [Instructions for installation](https://github.com/PowerShell/Win32-OpenSSH/wiki/Install-Win32-OpenSSH)

Click on "MSI Install Instrutions".
Click on "latest" to find the latest build of OpenSSH.
Click on the "OpenSSH+Win64-v9.2.2.0.msi".


**React Setup**:

Let's initiate the project to my personal github repo for easier sharing.

Thus far, the Ubuntu 20.04 server has git 2.25.1 installed on it already.

When I login to the server, the home directory(~) for this project is '/root/' .

```$ cd full-mern-stack-video
$ git init
$ git add .
$ git commit -m "Initial commit" -a
$ git remote add origin ssh://git@github.com:hambailey/FullStackMERNVideo.git
fatal: remote origin already exists.
$ git remote -v
origin https://github.com/codedanm/full-mern-stack-video (fetch)
origin https://github.com/codedanm/full-mern-stack-video (push)
```

So i looked up how to change the remote: https://www.digitalocean.com/community/tutorials/how-to-use-git-effectively says to use the following address(\<path\>) prefix of 'ssh://git@github...' using command <code>git remote add origin \<path\></code>. But I already have an origin from the previous project. So, I have to change it with the 'set-url' flag.

```
$ git remote set-url origin ssh://git@github.com:hambailey/FullStackMERNVideo.git
$ git remote -v
origin  ssh://git@github.com:hambailey/FullStackMERNVideo.git (fetch)
origin  ssh://git@github.com:hambailey/FullStackMERNVideo.git (push)
$ git push origin main
error: src refspec main does not match any
error: failed to push some refs to 'ssh://git@github.com:hambailey/FullStackMERNVideo.git'
```

"Recently Github/Git does not have a default "master" branch. "master" has been changed to "main" branch. So this may be a possible reason for this error."?

Maybe the 'main' branch is called 'master'.

```
$ git push origin master
error: src refspec master does not match any
error: failed to push some refs to 'ssh://git@github.com:hambailey/FullStackMERNVideo.git'
```

So, not the answer...

```
$ git commit -m "second commit, no changes"
On branch part1
Your branch is ahead of 'origin/part1' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
$ git push
ssh: Could not resolve hostname github.com:hambailey: Name or service not known
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
$ git add --all
$ git commit -m "Third Commit"
On branch part1
Your branch is ahead of 'origin/part1' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
$ git push origin main
error: src refspec main does not match any
error: failed to push some refs to 'ssh://git@github.com:hambailey/FullStackMERNVideo.git'
$ git push
ssh: Could not resolve hostname github.com:hambailey: Name or service not known
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
$ ssh-keygen -t rsa -b 4096 -C "[<private email>](mailto<private email>)"
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
$ id_ssh_MERNStackVideo
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in id_ssh_MERNStackVideo
Your public key has been saved in id_ssh_MERNStackVideo.pub
$ touch .gitignore </code>
$ $SSH_AGENT_PID
```
I feel like I made a mistake with my key. After further research, I changed the key names to their default 'id_rsa' and 'id_rsa.pub' and moved them into ~/.ssh/ . Now to add the '.ssh' directory to '.gitignore'.  But, I don't need to do that since the ssh keys are in a parent directory outside of the project directory|.git working directory.

<code>$ $SSH_AGENT_PID </code> Returns nothing, which means there is no agent running currently. <br><code>$ eval "$(ssh-agent -s)</code> will create one.

```
$ eval "$(ssh-agent -s)
Agent pid 847140
$ ssh-add ~/.ssh/id_rsa
Identity added: /root/.ssh/id_rsa ([<private email>](<private email>))
Added pub key to github account.

$ git push origin main
error: src refspec main does not match any
error: failed to push some refs to 'ssh://git@github.com:hambailey/FullStackMERNVideo.git'
```
https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories says the <code>git remote add origin \<path\></code> should have a ssh path that begins with <code>git@github...'</code> instead of <code>'ssh://git@github...'</code>. So let's try that.

```
$ git remote set-url origin [git@github.com](mailto:git@github.com):hambailey/FullStackMERNVideo.git
$ git remote -v
origin  [git@github.com](mailto:git@github.com):hambailey/FullStackMERNVideo.git (fetch)
origin  [git@github.com](mailto:git@github.com):hambailey/FullStackMERNVideo.git (push)
$ git push origin main
error: src refspec main does not match any
error: failed to push some refs to '[git@github.com](mailto:git@github.com):hambailey/FullStackMERNVideo.git'
```

Maybe I'm not asking the right question. Maybe I need to google a more specific situation: how to push a cloned repository to my own repository. In other words, I did not clone my repository. I cloned someone elses and need to change all the settings to push to my repository.

Let's check the branch names.

According to https://www.freecodecamp.org/news/error-src-refspec-master-does-not-match-any-how-to-fix-in-git/ , I should be able to fix <code>error: src refspec main does not match any</code> with <code>git checkout -b master</code> then <code>git push origin master</code>.

```
$ git branch -b
error: unknown switch 'b'
...
Specific git-branch actions:
...
-l, --list            list branch names
--show-current        show current branch name
$ git branch -l
* part1
$ git branch --show-current
part1
$ git push origin part1
The authenticity of host 'github.com (\<personal IP\>)' can't be established.
ECDSA key fingerprint is SHA256:p2QAMXNIC1TJYWeIOttrVc98/R1BUFWu3/LiyKgUfQM.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'github.com,<personal IP\>' (ECDSA) to the list of known hosts.
Enumerating objects: 58, done.
Counting objects: 100% (58/58), done.
Compressing objects: 100% (55/55), done.
Writing objects: 100% (58/58), 1.31 MiB | 2.73 MiB/s, done.
Total 58 (delta 11), reused 0 (delta 0)
remote: Resolving deltas: 100% (11/11), done.
remote: error: GH007: Your push would publish a private email address.
remote: You can make your email public or disable this protection by visiting:
remote: http://github.com/settings/emails
To github.com:hambailey/FullStackMERNVideo.git
 ! [remote rejected] part1 -> part1 (push declined due to email privacy restrictions)
error: failed to push some refs to '[git@github.com](mailto:git@github.com):hambailey/FullStackMERNVideo.git'
https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address

$ git config --global user.email
<personal email account>
$ git config --global user.email "[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)"
[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)
$ git push origin part1
Enumerating objects: 58, done.
...
 ! [remote rejected] part1 -> part1 (push declined due to email privacy restrictions)
```
I'm still pushing my personal email?

https://stackoverflow.com/questions/43863522/error-your-push-would-publish-a-private-email-address says
<code>5. Reset the author information on your last commit:
$git commit --amend --reset-author --no-edit</code>

Reset the author information on your last commit:
```
git commit --amend --reset-author --no-edit
```
Let's check my previous commit to see if it is true.
```
$ git log
commit a08d7cd9dd70ae8006a9733912e30260bdb6b6ff (HEAD -> part1)
Author: hambailey <personal email address>
Date:   Wed Jun 21 13:40:17 2023 +0000

    Initial Commit

commit 0845b19bcc537c290c3c692f793d549a0bee5109 (origin/part1, origin/HEAD)
Author: Mehul Mohan <[mehulmpt@gmail.com](mailto:mehulmpt@gmail.com)>
Date:   Fri Sep 10 22:25:15 2021 +0530

    Part 1
```
It sure is. So let's fix that.
```
$ git commit --amend --reset-author --no-edit
[part1 cf5f254] Initial Commit
 25 files changed, 31197 insertions(+), 13158 deletions(-)
 create mode 100644 client/package-lock.json
 rewrite client/src/App.js (95%)
 rewrite client/src/index.js (99%)
 create mode 100644 client/src/pages/Q1.js
 rewrite client/yarn.lock (76%)
 create mode 100644 server/static/asset-manifest.json
 create mode 100644 server/static/favicon.ico
 create mode 100644 server/static/index(server-static).js
 create mode 100644 server/static/index.html
 create mode 100644 server/static/logo192.png
 create mode 100644 server/static/logo512.png
 create mode 100644 server/static/manifest.json
 create mode 100644 server/static/robots.txt
 create mode 100644 server/static/static/css/main.e6c13ad2.css
 create mode 100644 server/static/static/css/main.e6c13ad2.css.map
 create mode 100644 server/static/static/js/main.8ba555e8.js
 create mode 100644 server/static/static/js/main.8ba555e8.js.LICENSE.txt
 create mode 100644 server/static/static/js/main.8ba555e8.js.map
 rewrite server/yarn.lock (66%)
```
Let's verify the change.
```
$ git log
commit cf5f254875e1a49a239561ad1c8058ca93ef82b9 (HEAD -> part1)
Author: hambailey <[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)>
Date:   Sat Jun 24 04:53:42 2023 +0000

    Initial Commit

commit 0845b19bcc537c290c3c692f793d549a0bee5109 (origin/part1, origin/HEAD)
Author: Mehul Mohan <[mehulmpt@gmail.com](mailto:mehulmpt@gmail.com)>
Date:   Fri Sep 10 22:25:15 2021 +0530

    Part 1
```
It removed my personal email. Let's try to push it now.
```
$ git push origin part1
Warning: Permanently added the ECDSA host key for IP address '\<personal IP\>' to the list of known hosts.
Enumerating objects: 58, done.
Counting objects: 100% (58/58), done.
Compressing objects: 100% (55/55), done.
Writing objects: 100% (58/58), 1.31 MiB | 4.25 MiB/s, done.
Total 58 (delta 11), reused 0 (delta 0)
remote: Resolving deltas: 100% (11/11), done.
remote:
remote: Create a pull request for 'part1' on GitHub by visiting:
remote:      https://github.com/hambailey/FullStackMERNVideo/pull/new/part1
remote:
To github.com:hambailey/FullStackMERNVideo.git
 * [new branch]      part1 -> part1
```
Let's verify the push by viewing my repo on github.

When I view the repo, I see "part1 had recent pushes 2 minutes ago" next to a 'Compare and pull request' button.

**I see it says I have 2 branches: 'main' and 'part1'. I also see it tells me my 'main' branch is not protected. I should look into this. The second branch is what I want it to have so I can practice updating from branches instead of pushing directly to main.

Let's try protecting the 'main' branch by clicking on the 'Protect this branch' button inside the 'main' branch listing.

I add 2 rules to 'main' branch: users cannot force push to branch. 

Let's try the 'Compare and pull request' (button). The code from the request is shown with color coded edits. It says above all the code: 
```
There isn’t anything to compare.
main and part1 are entirely different commit histories.
```
Let's try to rectify this into one history and find the proper way to do it.

Verifying the state of all branches on the server:
```
$ git status
On branch part1
Your branch is up to date with 'origin/part1'.

nothing to commit, working tree clean
$ git branch -r
  origin/HEAD -> origin/part1
  origin/part1
$ git branch -a
* part1
  remotes/origin/HEAD -> origin/part1
  remotes/origin/part1
```
It looks like I will have to merge the branches in the local CLI on the server. I am essentially appending the cloned repo commit history to my repo commit history.

https://stackoverflow.com/questions/3623755/why-does-my-git-branch-have-no-master shows me that most Git repositories use master as the main (and default) branch (before git changed it to 'main' as the default) - if you initialize a new Git repo via git init, it will have master checked out by default.

However, if you clone a repository, the default branch you have is whatever the remote's HEAD points to (HEAD is actually a symbolic ref that points to a branch name). So if the repository you cloned had a HEAD pointed to, say, foo, then your clone will just have a foo branch.

Github now creates a default branch called 'main' instead of 'master'.

I need to download the 'main' branch from my personal repo before I can merge the two branches. I have already changed the remote address to my personal repo and made a pull request of the cloned repo branch to my personal repo. But, I may have to delete that pull request. I can't merge 2 branches on the local CLI unless they are both available locally. So, let's 'fetch' that 'main' branch now.

```
$ git fetch
Warning: Permanently added the ECDSA host key for IP address '\<personal IP\>' to the list of known hosts.
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 637 bytes | 212.00 KiB/s, done.
From github.com:hambailey/FullStackMERNVideo
 * [new branch]      main       -> origin/main
$ git status
On branch part1
Your branch is up to date with 'origin/part1'.

nothing to commit, working tree clean
$ git branch -a
* part1
  remotes/origin/HEAD -> origin/part1
  remotes/origin/main
  remotes/origin/part1
```
Now that both branches are available locally. I can merge the two separate commit history branches. I want to make sure I merge the cloned repo's history into MY repo's branch. To do so, I need to have my repo's branch ('main') as the working commit history branch using the 'git checkout <branch name>'.
```
$ git checkout main
Branch 'main' set up to track remote branch 'main' from 'origin'.
Switched to a new branch 'main'
https://jeffkreeftmeijer.com/git-combine/#:~:text=That%20means%20you%20can%20also,unrelated%2Dhistories%20command%20line%20option.
```
There is a flag I can use for the merge command to merge commits from a completely different commit history.

To combine the two repositories, first add the second repository as a remote to the first. Then, run git fetch to fetch its branch information:
```
git remote add two ../two
git fetch two
```
Then merge, with the remote set up, merge the second repository’s history into the first by using the --allow-unrelated-histories flag:
```
git merge two/main --allow-unrelated-histories
Merge made by the 'recursive' strategy.
 two.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 two.txt
```
Unlike [extracting part of a repository](https://jeffkreeftmeijer.com/git-extract/)—which rewrites history by definition—combining repositories is done by merging their two histories. This means the commits from the second repository are appended to the ones from the first, retaining history:
```
git log
commit 0bd5727a597077b5a5db9590b3f6aaf70eb10b60
Merge: 733ed00 43d2970
Author: Alice <[alice@example.com](mailto:alice@example.com)>
Date:   Sun Aug 8 20:13:01 2021 +0200

    Merge remote-tracking branch 'two/main' into main

commit 43d2970b4dafa21477e1a5a86cad45bc5e798696
Author: Bob <[bob@example.com](mailto:bob@example.com)>
Date:   Sun Aug 8 20:12:44 2021 +0200

    Add two.txt

commit 733ed008d41505623d6f3b5dbee7d1841a959c34
Author: Alice <[alice@example.com](mailto:alice@example.com)>
Date:   Sun Aug 8 20:12:38 2021 +0200

    Add one.txt
```
It looks like for my case, I need to <code>git merge part1 -allow-unrelated-histories</code>. How can I reverse this in case I did it in the wrong order? unmerge?

https://www.freecodecamp.org/news/git-undo-merge-how-to-revert-the-last-merge-commit-in-git/
```
Firstly, you need to check for the commit hash (or id) so you can use it to go back to the previous commit.

To check for the hash, run git log or git reflog. git reflog is a better option because things are more readable with it.
...
If you are not sure of the hash of the last commit, you can run git reset --hard HEAD~1 to go back to the commit before the merge.
Note that when you use the --hard flag to undo a merge, any uncommitted change will be reverted.
To undo a merge with the --merge flag, run git reflog to see the hashes of commits, then run git reset --merge previous-commit.
You can also use the HEAD keyword with the --merge flag by running git reset --merge HEAD~1.
TLDR: the --hard flag removes uncommitted changes, while the --merge flag keeps uncommitted changes.
```
```
$ git reflog
4bfcd23 (HEAD -> main, origin/main) HEAD@{0}: checkout: moving from part1 to main
cf5f254 (origin/part1, origin/HEAD, part1) HEAD@{1}: commit (amend): Initial Commit
a08d7cd HEAD@{2}: commit: Initial Commit
0845b19 HEAD@{3}: clone: from https://github.com/codedamn/full-mern-stack-video
```
Now let's try the merge.
```
$ git merge part1
fatal: refusing to merge unrelated histories
```
Excellent, it refused without the flag and verified they have two different histories.
```
$ git merge part1 --allow-unrelated-histories
```
The merge opens 'nano' to edit a file, but it is to type in a message for this 'commit'. It says at the top, "Merge branch 'part1' into main." This seems to be the commit's message. I exited and it saved the file:
```
Merge made by the 'recursive' strategy.
 .gitignore                                           |    17 +
 client/package-lock.json                             | 19813 ++++++++++++++++++++++++++++++++++
 client/package.json                                  |    47 +
 client/public/favicon.ico                            |   Bin 0 -> 3870 bytes
 client/public/index.html                             |    43 +
 client/public/logo192.png                            |   Bin 0 -> 5347 bytes
 client/public/logo512.png                            |   Bin 0 -> 9664 bytes
 client/public/manifest.json                          |    25 +
 client/public/robots.txt                             |     3 +
 client/src/App.js                                    |    58 +
 client/src/index.css                                 |    13 +
 client/src/index.js                                  |    18 +
 client/src/pages/Dashboard.js                        |    78 +
 client/src/pages/Login.js                            |    57 +
 client/src/pages/Q1.js                               |     1 +
 client/src/pages/Register.js                         |    64 +
 client/yarn.lock                                     | 10156 +++++++++++++++++
 server/index.js                                      |   114 +
 server/models/user.model.js                          |    27 +
 server/package.json                                  |    17 +
 server/static/asset-manifest.json                    |    13 +
 server/static/favicon.ico                            |   Bin 0 -> 3870 bytes
 server/static/index(server-static).js                |    69 +
 server/static/index.html                             |    19 +
 server/static/logo192.png                            |   Bin 0 -> 5347 bytes
 server/static/logo512.png                            |   Bin 0 -> 9664 bytes
 server/static/manifest.json                          |    25 +
 server/static/robots.txt                             |     3 +
 server/static/static/css/main.e6c13ad2.css           |     2 +
 server/static/static/css/main.e6c13ad2.css.map       |     1 +
 server/static/static/js/main.8ba555e8.js             |     3 +
 server/static/static/js/main.8ba555e8.js.LICENSE.txt |    63 +
 server/static/static/js/main.8ba555e8.js.map         |     1 +
 server/yarn.lock                                     |   862 ++
 34 files changed, 31612 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 client/package-lock.json
 create mode 100644 client/package.json
 create mode 100644 client/public/favicon.ico
 create mode 100644 client/public/index.html
 create mode 100644 client/public/logo192.png
 create mode 100644 client/public/logo512.png
 create mode 100644 client/public/manifest.json
 create mode 100644 client/public/robots.txt
 create mode 100644 client/src/App.js
 create mode 100644 client/src/index.css
 create mode 100644 client/src/index.js
 create mode 100644 client/src/pages/Dashboard.js
 create mode 100644 client/src/pages/Login.js
 create mode 100644 client/src/pages/Q1.js
 create mode 100644 client/src/pages/Register.js
 create mode 100644 client/yarn.lock
 create mode 100644 server/index.js
 create mode 100644 server/models/user.model.js
 create mode 100644 server/package.json
 create mode 100644 server/static/asset-manifest.json
 create mode 100644 server/static/favicon.ico
 create mode 100644 server/static/index(server-static).js
 create mode 100644 server/static/index.html
 create mode 100644 server/static/logo192.png
 create mode 100644 server/static/logo512.png
 create mode 100644 server/static/manifest.json
 create mode 100644 server/static/robots.txt
 create mode 100644 server/static/static/css/main.e6c13ad2.css
 create mode 100644 server/static/static/css/main.e6c13ad2.css.map
 create mode 100644 server/static/static/js/main.8ba555e8.js
 create mode 100644 server/static/static/js/main.8ba555e8.js.LICENSE.txt
 create mode 100644 server/static/static/js/main.8ba555e8.js.map
 create mode 100644 server/yarn.lock
```
Now that I created a new commit. Let's verify the logs.

The pull request button on github disappeared and there does not appear to be any requests pending. When I try to pull request between main and part1, it still says they have separate histories.
```
$ git log
commit de46e74ce6683aedc751e42966505605115b8f7c (HEAD -> main)
Merge: 4bfcd23 cf5f254
Author: hambailey <[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)>
Date:   Sat Jun 24 08:13:52 2023 +0000

            Merge branch 'part1' into main

commit cf5f254875e1a49a239561ad1c8058ca93ef82b9 (origin/part1, origin/HEAD, part1)
Author: hambailey <[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)>
Date:   Sat Jun 24 04:53:42 2023 +0000

    Initial Commit

commit 4bfcd23d8180a4a972d602dcf86e1c21953fbbe3 (origin/main)
Author: hambailey <[1325044+hambailey@users.noreply.github.com](mailto:1325044%2Bhambailey@users.noreply.github.com)>
Date:   Wed Jun 21 09:29:34 2023 -0400

    Initial commit

commit 0845b19bcc537c290c3c692f793d549a0bee5109
Author: Mehul Mohan <[mehulmpt@gmail.com](mailto:mehulmpt@gmail.com)>
Date:   Fri Sep 10 22:25:15 2021 +0530

    Part 1
$ git branch -a
* main
  part1
  remotes/origin/HEAD -> origin/part1
  remotes/origin/main
  remotes/origin/part1
$ git status
On branch main
Your branch is ahead of 'origin/main' by 3 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
Let's try pushing.
```
$ git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 389 bytes | 389.00 KiB/s, done.
Total 2 (delta 0), reused 0 (delta 0)
To github.com:hambailey/FullStackMERNVideo.git
   4bfcd23..de46e74  main -> main
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```
Looks like a success! And it looks like I do not have to manage a pull request. Does it offer a pull request only if I am asking to push a merge to the main? Wait, no? I just did that. What triggers a pull request button on github? 

Let's delete the branches that are no longer necessary.
```
$ git branch --delete part1
Deleted branch part1 (was cf5f254).
```
This deleted the local branch called 'part1'. Now to delete the remote branch from my personal repo.
```
$ git push origin -d part1
Warning: Permanently added the ECDSA host key for IP address '\<personal IP\>' to the list of known hosts.
To github.com:hambailey/FullStackMERNVideo.git
 - [deleted]         part1
$ git branch -a
warning: ignoring broken ref refs/remotes/origin/HEAD
* main
  remotes/origin/main
```
Verified: github now shows only 1 branch called 'main'. Lets fix this last warning "warning: ignoring broken ref refs/remotes/origin/HEAD".

https://stackoverflow.com/questions/45811971/warning-ignoring-broken-ref-refs-remotes-origin-head
```
$ git symbolic-ref refs/remotes/origin/HEAD refs/remotes/origin/main
```
Editing the HEAD was successful.

# Install and Run React Locally on Windows 10
git clone https://github.com/codedamn/full-mern-stack-video

