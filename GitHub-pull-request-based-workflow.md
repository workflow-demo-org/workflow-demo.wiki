## Summary of the workflow:
* Single developer of a feature uses github forked repository.
* One feature at a time proposed to merge into the upstream repo.
* The branch is kept in sync with the upstream trunk.
* Synchronization with rebasing always: `git pull --rebase upstream master`.

> **NOTE:** there indeed was the Alice's permanent coworker Bob somewhere in this workflow, but he was let go when the exposure was simplified. Do not be surprised by missing him by the time you reach the end!

## I. An upstream (main) repository is created.

    kkm@kaldibox:~/workflow/upstream$ seq -f "%02.0f" 10 >mainfile.txt
    kkm@kaldibox:~/workflow/upstream$ git init
    Initialized empty Git repository in /home/kkm/workflow/upstream/.git/
    kkm@kaldibox:~/workflow/upstream$ git add mainfile.txt 
    kkm@kaldibox:~/workflow/upstream$ git commit -m 'UPSTREAM: Initial state of the mainfile.txt'
    [master (root-commit) b67ec06] UPSTREAM: Initial state of the mainfile.txt
     1 file changed, 10 insertions(+)
     create mode 100644 mainfile.txt
    kkm@kaldibox:~/workflow/upstream$ git remote add origin git@github.com:workflow-demo-org/workflow-demo.git
    kkm@kaldibox:~/workflow/upstream$ git push -u origin master
    Counting objects: 3, done.
    Writing objects: 100% (3/3), 281 bytes | 0 bytes/s, done.
    Total 3 (delta 0), reused 0 (delta 0)
    To git@github.com:workflow-demo-org/workflow-demo.git
     * [new branch]      master -> master
    Branch master set up to track remote branch master from origin.

Now it is available at [https://github.com/workflow-demo-org/workflow-demo]

## II. The repository has been forked by Alice

After fork, the repository is at [https://github.com/kkm000/workflow-demo]. Forking is necessary so that GitHub knows that the repositories have a parent-child relation. Simply cloning a repository and pushing it will not allow creating pull requests across repository boundaries.

Alice then clones her fork to desktop:

    alice@kaldibox:~/workflow/alice$ git clone git@github.com:kkm000/workflow-demo.git . 
    Cloning into '.'...
    remote: Counting objects: 3, done.
    remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
    Receiving objects: 100% (3/3), done.
    Checking connectivity... done.

Then she adds a reference to the upstream (the main) repository to pull changes from it. This change persists with the local clone:

    alice@kaldibox:~/workflow/alice$ git remote add -f -t master upstream git@github.com:workflow-demo-org/workflow-demo.git
    From github.com:workflow-demo-org/workflow-demo
     * [new branch]      master     -> upstream/master

The `-f` tells git to fetch data from the remote immediately, so that a pointer to the remote branch `upstream/master` is immediately established. The `-t master` is optional, and restricts the fetched data to the upstream's `master` branch. 
 
## III. Alice commits a change

    alice@kaldibox:~/workflow/alice$ vi mainfile.txt 
    alice@kaldibox:~/workflow/alice$ git diff
    diff --git a/mainfile.txt b/mainfile.txt
    index bce7098..8dd0e34 100644
    --- a/mainfile.txt
    +++ b/mainfile.txt
    @@ -1,6 +1,7 @@
     01
     02
     03
    +ALICE's first change.
     04
     05
     06
    alice@kaldibox:~/workflow/alice$ git commit -am "ALICE's first change."
    [master 79a3cd7] ALICE's first change.
     1 file changed, 1 insertion(+)

Alice's local repository `master` branch shows her commit on top of mainstream change(s).
  
    alice@kaldibox:~/workflow/alice$ git log
    commit 79a3cd7a6dede2010c059d4a2842dbd8f75733a0
    Author: Alice <alice@example.com>
    Date:   Tue Apr 7 11:36:14 2015 -0700
    
        ALICE's first change.
    
    commit b67ec06cb66944c483bd0b050c3f5613f7448ae1
    Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
    Date:   Tue Apr 7 11:24:16 2015 -0700
    
        UPSTREAM: Initial state of the mainfile.txt
    
## IV. Alice pulls an upstream commit in a smart way.

A change has been made in upstream repository.

    kkm@kaldibox:~/workflow/upstream$ vi mainfile.txt 
    kkm@kaldibox:~/workflow/upstream$ git diff
    diff --git a/mainfile.txt b/mainfile.txt
    index bce7098..22cc438 100644
    --- a/mainfile.txt
    +++ b/mainfile.txt
    @@ -1,5 +1,6 @@
     01
     02
    +UPSTREAM change.
     03
     04
     05
    kkm@kaldibox:~/workflow/upstream$ git commit -am "UPSTREAM change."
    [master 5f68cf8] UPSTREAM change.
     1 file changed, 1 insertion(+)
    kkm@kaldibox:~/workflow/upstream$ git push origin master
    Counting objects: 3, done.
    Writing objects: 100% (3/3), 314 bytes | 0 bytes/s, done.
    Total 3 (delta 0), reused 0 (delta 0)
    To git@github.com:workflow-demo-org/workflow-demo.git
       b67ec06..5f68cf8  master -> master

Suppose Alice wants to merge it locally.
But she does not want to mix the changes or interleave them with her work. Rather, she want her changes
always look as if they are applied on top of development master branch. This is essentially what happens
in Subversion when local sandbox is updated to match the central tree: local changes applied on top of the
tree head state. As with Subversion, a conflict is possible. 
**Unlike Subversion, your changes are already committed into your local git clone**, 
so if you make a mess trying to resolve a merge conflict, you can "go back in time" with a single
command and start over!

Rebasing upstream changes under your changes is also an important step to allow your own changes to merge back cleanly
into your master branch, if you maintain it continuously. Otherwise, you might get a conflict with your own changes,
and your history will diverge with the upstream main line. 

In Alice's case, there was not a conflict, as the upstream change merges cleanly. 

    alice@kaldibox:~/workflow/alice$ git pull --rebase upstream master
    remote: Counting objects: 3, done.
    remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
    Unpacking objects: 100% (3/3), done.
    From github.com:workflow-demo-org/workflow-demo
     * branch            master     -> FETCH_HEAD
       b67ec06..5f68cf8  master     -> upstream/master
    First, rewinding head to replay your work on top of it...
    Applying: ALICE's first change.
    Using index info to reconstruct a base tree...
    M	mainfile.txt
    Falling back to patching base and 3-way merge...
    Auto-merging mainfile.txt
    
The log above indicates that git had to 3-way merge a file (because there were both "local" and "remote" changes). Examine the file:

    alice@kaldibox:~/workflow/alice$ head mainfile.txt 
    01
    02
    UPSTREAM change.
    03
    ALICE's first change.
    04
    05
    06
    07
    08

And the rebase magic shows that your change went on top of upstream changes! See that the history graph is linear: there was not a merge actually (just as there is no merge recorded when you do `svn update`).

    alice@kaldibox:~/workflow/alice$ git log --graph 
    * commit 04bfb363b842ba7ae34d48b0ec07f1faa7fd5ad3
    | Author: Alice <alice@example.com>
    | Date:   Tue Apr 7 11:36:14 2015 -0700
    | 
    |     ALICE's first change.
    |  
    * commit 5f68cf82eba406d65037126c9462bfac16492ce7
    | Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
    | Date:   Tue Apr 7 11:40:34 2015 -0700
    | 
    |     UPSTREAM change.
    |  
    * commit b67ec06cb66944c483bd0b050c3f5613f7448ae1
      Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
      Date:   Tue Apr 7 11:24:16 2015 -0700
      
          UPSTREAM: Initial state of the mainfile.txt

## V. Alice submits her work

Let Alice do another commit. Think there could be a dozen if the work took a considerable time.

    alice@kaldibox:~/workflow/alice$ vi mainfile.txt 
    alice@kaldibox:~/workflow/alice$ git diff
    diff --git a/mainfile.txt b/mainfile.txt
    index ec31950..5539475 100644
    --- a/mainfile.txt
    +++ b/mainfile.txt
    @@ -3,6 +3,7 @@
     UPSTREAM change.
     03
     ALICE's first change.
    +ALICE's second change.
     04
     05
     06
    alice@kaldibox:~/workflow/alice$ git commit -am "ALICE's second change."
    [master 4a3f6da] ALICE's second change.
     1 file changed, 1 insertion(+)
    
> **ADVANCED:** I would often use `git rebase` to _squash_ my work into a single commit before submitting.
This is optional, but helps keep the upstream trunk history cleaner. You should understand the main
implication of rebasing: **rebasing is rewriting history**. So if you shared your branch with anyone who
would have by any chance modified it, there will be a conflict that is hard to resolve. If the branch
is yours and yours alone, and you do not modify the same branch in other clones of your GitHub fork,
(on another machine or in another directory, for example), then go for it. In our example, we did not
even push the branch to GitHub, so it would be totally fine to squish. If, however, you pushed your
branch already, git will get angry at you when you push a branch with its history rewritten, and (only
if absolutely sure) you'll have to push with the `-f` (force) command-line switch.
 
In our case Alice is a beginner and decides to bypass the squishing. She pushes changes to 
her GitHub fork's (locally known as origin, run `git remote -v` to see) `master` branch:

    alice@kaldibox:~/workflow/alice$ git push origin master
    Counting objects: 9, done.
    Delta compression using up to 4 threads.
    Compressing objects: 100% (5/5), done.
    Writing objects: 100% (9/9), 837 bytes | 0 bytes/s, done.
    Total 9 (delta 1), reused 0 (delta 0)
    To git@github.com:kkm000/workflow-demo.git
       b67ec06..4a3f6da  master -> master
    
Then creates [a pull request](https://github.com/workflow-demo-org/workflow-demo/pull/1)
in GitHub interface. Note she used _Alice's pull request title_ and
_Alice's pull request title_ to see where these comments ends up after the pull request is merged.

Suppose the request has been accepted (an _LGTM_ comment indicates just that). So the request will
be merged into the upstream repository with a click of the button in GitHub.

We can look at how GitHub has nicely grouped Alice's commits into a `no-ff` merge, identifying the
maintainer who integrated the request. Here's the upstream's view of the log:

    kkm@kaldibox:~/workflow/upstream$ git log --graph 
    *   commit 5b0725a1223c77e476f336b4c51a1385086e5fb3
    |\  Merge: 5f68cf8 4a3f6da
    | | Author: Kirill Katsnelson <kkm@pobox.com>
    | | Date:   Tue Apr 7 12:59:09 2015 -0700
    | | 
    | |     Merge pull request #1 from kkm000/master
    | |     
    | |     Alice's pull request title
    | |   
    | * commit 4a3f6da7898cde48433cb720fd61baa770519bf8
    | | Author: Alice <alice@example.com>
    | | Date:   Tue Apr 7 12:24:48 2015 -0700
    | | 
    | |     ALICE's second change.
    | |   
    | * commit 04bfb363b842ba7ae34d48b0ec07f1faa7fd5ad3
    |/  Author: Alice <alice@example.com>
    |   Date:   Tue Apr 7 11:36:14 2015 -0700
    |   
    |       ALICE's first change.
    |  
    * commit 5f68cf82eba406d65037126c9462bfac16492ce7
    | Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
    | Date:   Tue Apr 7 11:40:34 2015 -0700
    | 
    |     UPSTREAM change.
    |  
    * commit b67ec06cb66944c483bd0b050c3f5613f7448ae1
      Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
      Date:   Tue Apr 7 11:24:16 2015 -0700
      
          UPSTREAM: Initial state of the mainfile.txt
    
> **ADVANCED:** This is how the default, single-button-click merge looks like. It is possible
to apply alternative request merging workflows from command line, but they require, obviously, more maintainer's
effort that a single button click.

## VI. Close the loop

Alice decides she will maintain the master branch in sync with the main trunk (as you normally keep your svn sandbox in sync).

    alice@kaldibox:~/workflow/alice$ git pull --rebase upstream master
    remote: Counting objects: 1, done.
    remote: Total 1 (delta 0), reused 1 (delta 0), pack-reused 0
    Unpacking objects: 100% (1/1), done.
    From github.com:workflow-demo-org/workflow-demo
     * branch            master     -> FETCH_HEAD
       5f68cf8..5b0725a  master     -> upstream/master
    First, rewinding head to replay your work on top of it...
    Fast-forwarded master to 5b0725a1223c77e476f336b4c51a1385086e5fb3.
    alice@kaldibox:~/workflow/alice$ git log --graph 
    *   commit 5b0725a1223c77e476f336b4c51a1385086e5fb3
    |\  Merge: 5f68cf8 4a3f6da
    | | Author: Kirill Katsnelson <kkm@pobox.com>
    | | Date:   Tue Apr 7 12:59:09 2015 -0700
    | | 
    | |     Merge pull request #1 from kkm000/master
    | |     
    | |     Alice's pull request title
    | |   
    | * commit 4a3f6da7898cde48433cb720fd61baa770519bf8
    | | Author: Alice <alice@example.com>
    | | Date:   Tue Apr 7 12:24:48 2015 -0700
    | | 
    | |     ALICE's second change.
    | |   
    | * commit 04bfb363b842ba7ae34d48b0ec07f1faa7fd5ad3
    |/  Author: Alice <alice@example.com>
    |   Date:   Tue Apr 7 11:36:14 2015 -0700
    |   
    |       ALICE's first change.
    |  
    * commit 5f68cf82eba406d65037126c9462bfac16492ce7
    | Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
    | Date:   Tue Apr 7 11:40:34 2015 -0700
    | 
    |     UPSTREAM change.
    |  
    * commit b67ec06cb66944c483bd0b050c3f5613f7448ae1
      Author: Kirill Katsnelson (kkm) <kkm@pobox.com>
      Date:   Tue Apr 7 11:24:16 2015 -0700
      
          UPSTREAM: Initial state of the mainfile.txt

Since her commits were already there, only one object had to be pulled from upstream (the commit `5b0725`).
Since it points to _two_ parents, 5f68cf8 and 4a3f6da, the graph has two paths from `5b0725` to `5f68cf8`,
but otherwise the merge commit itself is empty (i. e. contains no own changes to files):

    alice@kaldibox:~/workflow/alice$ git diff 4a3f6d..5b0725 .
    alice@kaldibox:~/workflow/alice$ 