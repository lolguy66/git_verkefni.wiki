
alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ mkdir verkefni

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ cd verkefni

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni
$ cd ~

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ cd verkefni/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni
$ git init
Initialized empty Git repository in C:/Users/alexa/verkefni/.git/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git branch

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git clone --bare https://github.com/gestskoli/git_skilaverkefni_grunnur.git
Cloning into bare repository 'git_skilaverkefni_grunnur.git'...
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 5 (delta 0), reused 5 (delta 0), pack-reused 0
Unpacking objects: 100% (5/5), done.

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git
Logon failed, use ctrl+c to cancel basic credential prompt.
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/lolguy66/git_verkefni.git/'

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git
Logon failed, use ctrl+c to cancel basic credential prompt.
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/lolguy66/git_verkefni.git/'

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git
No refs in common and none specified; doing nothing.
Perhaps you should specify a branch such as 'master'.
Everything up-to-date

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git/master
remote: Not Found
fatal: repository 'https://github.com/lolguy66/git_verkefni.git/master/' not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git
No refs in common and none specified; doing nothing.
Perhaps you should specify a branch such as 'master'.
Everything up-to-date

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ branch
bash: branch: command not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ git branch

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ ls
git_skilaverkefni_grunnur.git/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni (master)
$ cd git_*

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni/git_skilaverkefni_grunnur.git (BARE:master)
$ git push --mirror https://github.com/lolguy66/git_verkefni.git
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 915.51 KiB | 19.48 MiB/s, done.
Total 5 (delta 0), reused 0 (delta 0)
To https://github.com/lolguy66/git_verkefni.git
 * [new branch]      master -> master

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni/git_skilaverkefni_grunnur.git (BARE:master)
$ cd Desktom/gitverkefni
bash: cd: Desktom/gitverkefni: No such file or directory

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni/git_skilaverkefni_grunnur.git (BARE:master)
$ cd Desktop/gitverkefni
bash: cd: Desktop/gitverkefni: No such file or directory

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/verkefni/git_skilaverkefni_grunnur.git (BARE:master)
$ cd ~

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ l
bash: l: command not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ ls
'3D Objects'/
 AppData/
'Application Data'@
 Contacts/
 Cookies@
 Desktop/
 Documents/
 Downloads/
 Favorites/
 Links/
'Local Settings'@
 MicrosoftEdgeBackups/
 Music/
'My Documents'@
 NetHood@
 NTUSER.DAT
 ntuser.dat.LOG1
 ntuser.dat.LOG2
 NTUSER.DAT{c7d3b489-f4b4-11e9-9a2d-e7ee663af4dc}.TM.blf
 NTUSER.DAT{c7d3b489-f4b4-11e9-9a2d-e7ee663af4dc}.TMContainer00000000000000000001.regtrans-ms
 NTUSER.DAT{c7d3b489-f4b4-11e9-9a2d-e7ee663af4dc}.TMContainer00000000000000000002.regtrans-ms
 ntuser.ini
 OneDrive/
 Pictures/
 PrintHood@
 PycharmProjects/
 Recent@
 Roaming/
'Saved Games'/
 Searches/
 SendTo@
 Skóli/
'Start Menu'@
 Templates@
 venv/
 verkefni/
 Videos/
'VirtualBox VMs'/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ pwd
/c/Users/alexa

alexa@LAPTOP-IKB8T7KJ MINGW64 ~
$ cd Desktop

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ l
bash: l: command not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ ls
 æfingarritgerð.rtf                       kassimeðlás.svg
 AEfingFyrirProf.rtf                     'Koparborgin kafli 1-3.rtf'
'Bárðar saga snæfellsás spurningar.rtf'   linux/
 Command_And_Conquer_Red_Alert/           lolguy66.github.io/
 desktop.ini                              markdowntilbuid.md
 Discord.lnk*                            'Microsoft Edge.lnk'*
 fuckViktor/                             'New Text Document.bat'
 geymsla/                                'New Text Document.txt'
 gitverkefni/                             QuickJoint-master.zip
 homework.html                           'Rockstar Games Launcher.lnk'*
'hp acc.txt'                              sida.css
 html_base.html                           sida.html
 íðrliðleikiglósur.rtf                   'sjónarhorn og persónusköpun.rtf'
 index.html                               Spotify.lnk*
 Inkscape_LivingHinge-extension.zip       Stílbrögð.rtf
 Íslmunnlegt.rtf                          Texti.rtf
 ÍslRitgerðKoparborg.rtf                  tími.rtf
 Íslverkefni.rtf                          verkefni_5/
 íslverkefnisjónarhorn.rtf                verkefni_6/
 kassi.svg                               'Visual Studio Code.lnk'*

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ cd gitverkefni

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ git pull
fatal: not a git repository (or any of the parent directories): .git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ ls
gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ git add gitverkefni.md
fatal: not a git repository (or any of the parent directories): .git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ git add
fatal: not a git repository (or any of the parent directories): .git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ cd ../

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ ls
 æfingarritgerð.rtf                       kassimeðlás.svg
 AEfingFyrirProf.rtf                     'Koparborgin kafli 1-3.rtf'
'Bárðar saga snæfellsás spurningar.rtf'   linux/
 Command_And_Conquer_Red_Alert/           lolguy66.github.io/
 desktop.ini                              markdowntilbuid.md
 Discord.lnk*                            'Microsoft Edge.lnk'*
 fuckViktor/                             'New Text Document.bat'
 geymsla/                                'New Text Document.txt'
 gitverkefni/                             QuickJoint-master.zip
 homework.html                           'Rockstar Games Launcher.lnk'*
'hp acc.txt'                              sida.css
 html_base.html                           sida.html
 íðrliðleikiglósur.rtf                   'sjónarhorn og persónusköpun.rtf'
 index.html                               Spotify.lnk*
 Inkscape_LivingHinge-extension.zip       Stílbrögð.rtf
 Íslmunnlegt.rtf                          Texti.rtf
 ÍslRitgerðKoparborg.rtf                  tími.rtf
 Íslverkefni.rtf                          verkefni_5/
 íslverkefnisjónarhorn.rtf                verkefni_6/
 kassi.svg                               'Visual Studio Code.lnk'*

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ git add gitverkefni
fatal: not a git repository (or any of the parent directories): .git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop
$ cd gitverkefni

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ ls
gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ git add gitverkefni.md
fatal: not a git repository (or any of the parent directories): .git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni
$ git init
Initialized empty Git repository in C:/Users/alexa/Desktop/gitverkefni/.git/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ commit -m 'svar 1'
bash: commit: command not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 1'

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'alexa@LAPTOP-IKB8T7KJ.(none)')

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git config --global user.email "alexanderflotti@gmail.com"

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git config --global user.name "lolguy66"

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>


alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git init
Reinitialized existing Git repository in C:/Users/alexa/Desktop/gitverkefni/.git/

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>


alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   gitverkefni.md


alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 1'
[master (root-commit) 3f7b310] svar 1
 1 file changed, 6 insertions(+)
 create mode 100644 gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git status
On branch master
nothing to commit, working tree clean

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 2'
[master a1f95ec] svar 2
 1 file changed, 5 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git log
commit a1f95ec4cd23853d7b2eccc21363d23e7065a419 (HEAD -> master)
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:22:08 2019 +0000

    svar 2

commit 3f7b31044555adfcbd0aa41e5c2e49563d2ad40f
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:19:10 2019 +0000

    svar 1

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 3'
[master bf0f681] svar 3
 1 file changed, 6 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 4'
On branch master
nothing to commit, working tree clean

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 4'
[master ddb105f] svar 4
 1 file changed, 3 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git log
commit ddb105fc6f3109c083a5ebf8a7699d76246e1e08 (HEAD -> master)
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:37:23 2019 +0000

    svar 4

commit bf0f6814105bfac8a86e82ef44012e3ac04041f9
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:34:34 2019 +0000

    svar 3

commit a1f95ec4cd23853d7b2eccc21363d23e7065a419
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:22:08 2019 +0000

    svar 2

commit 3f7b31044555adfcbd0aa41e5c2e49563d2ad40f
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:19:10 2019 +0000

    svar 1

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 5'
[master f8a9d12] svar 5
 1 file changed, 3 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 6'
[master 7e58a86] svar 6
 1 file changed, 3 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git add gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git commit -m 'svar 7'
[master d2c81de] svar 7
 1 file changed, 3 insertions(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git log
commit d2c81de01b5dbf21bab83eaafcf00a0b0457ccf0 (HEAD -> master)
Author: lolguy66 <alexanderflotti@gmail.com>
commit d2c81de01b5dbf21bab83eaafcf00a0b0457ccf0 (HEAD -> master)
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:50:54 2019 +0000

    svar 7

commit 7e58a862991e65fd5082ce71d84bb472bf7e1452
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:42:29 2019 +0000

    svar 6

commit f8a9d12d1c56d82fb4f8196fb0c9d3ee0b7bedaf
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:41:27 2019 +0000

    svar 5

commit ddb105fc6f3109c083a5ebf8a7699d76246e1e08
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:37:23 2019 +0000

    svar 4

commit bf0f6814105bfac8a86e82ef44012e3ac04041f9
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:34:34 2019 +0000

    svar 3

commit a1f95ec4cd23853d7b2eccc21363d23e7065a419
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:22:08 2019 +0000

    svar 2

commit 3f7b31044555adfcbd0aa41e5c2e49563d2ad40f
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:19:10 2019 +0000

    svar 1

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (master)
$ git checkout f8a9d12
Note: switching to 'f8a9d12'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at f8a9d12 svar 5

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git branch verkefni277

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni227
error: pathspec 'verkefni227' did not match any file(s) known to git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git branch verkefni277
fatal: A branch named 'verkefni277' already exists.

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni227
error: pathspec 'verkefni227' did not match any file(s) known to git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni227
error: pathspec 'verkefni227' did not match any file(s) known to git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git commit
HEAD detached at f8a9d12
Changes not staged for commit:
        modified:   gitverkefni.md

no changes added to commit

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git commit gitverkefni.md
hint: Waiting for your editor to close the file...
[detached HEAD 4d74f94] haa?
 1 file changed, 1 insertion(+), 1 deletion(-)

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((4d74f94...))
$ log
bash: log: command not found

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((4d74f94...))
$ git log
commit 4d74f94762a751804f1f69a16566b85725032aca (HEAD)
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 14:02:10 2019 +0000

    haa?

commit f8a9d12d1c56d82fb4f8196fb0c9d3ee0b7bedaf (verkefni277)
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:41:27 2019 +0000

    svar 5

commit ddb105fc6f3109c083a5ebf8a7699d76246e1e08
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:37:23 2019 +0000

    svar 4

commit bf0f6814105bfac8a86e82ef44012e3ac04041f9
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:34:34 2019 +0000

    svar 3

commit a1f95ec4cd23853d7b2eccc21363d23e7065a419
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:22:08 2019 +0000

    svar 2

commit 3f7b31044555adfcbd0aa41e5c2e49563d2ad40f
Author: lolguy66 <alexanderflotti@gmail.com>
Date:   Wed Nov 20 13:19:10 2019 +0000

    svar 1

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((4d74f94...))
$ git checkout f8a9d12
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  4d74f94 haa?

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> 4d74f94

HEAD is now at f8a9d12 svar 5

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni 227
error: pathspec 'verkefni' did not match any file(s) known to git
error: pathspec '227' did not match any file(s) known to git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni227
error: pathspec 'verkefni227' did not match any file(s) known to git

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git branch verkefni227

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni ((f8a9d12...))
$ git checkout verkefni227
Switched to branch 'verkefni227'
M       gitverkefni.md

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (verkefni227)
$ git push -u origin verkefni227
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (verkefni227)
$ git push -u origin verkefni227
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (verkefni227)
$ git remote

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (verkefni227)
$ git push -u https://github.com/lolguy66/git_verkefni.git verkefni227
Enumerating objects: 15, done.
Counting objects: 100% (15/15), done.
Delta compression using up to 8 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (15/15), 1.67 KiB | 284.00 KiB/s, done.
Total 15 (delta 4), reused 0 (delta 0)
remote: Resolving deltas: 100% (4/4), done.
remote:
remote: Create a pull request for 'verkefni227' on GitHub by visiting:
remote:      https://github.com/lolguy66/git_verkefni/pull/new/verkefni227
remote:
To https://github.com/lolguy66/git_verkefni.git
 * [new branch]      verkefni227 -> verkefni227
Branch 'verkefni227' set up to track remote branch 'verkefni227' from 'https://github.com/lolguy66/git_verkefni.git'.

alexa@LAPTOP-IKB8T7KJ MINGW64 ~/Desktop/gitverkefni (verkefni227)
$
