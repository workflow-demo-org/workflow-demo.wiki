Git is a distributed version control system. This means that, unlike Subversion, there are multiple copies of the repository, and the changes are transferred between these copies in multiple different ways explicitly, but most of the time one's work is backed by a single copy of the repository. Because of this multiplicity of copies, there are multiple possible _workflows_ that you may want to follow. Here's one we think best suits you if you just want to _compile and use_ Kaldi at first, but then at some point optionally decide to _contribute_ your work back to the project.

# First-time Git setup

If you have never used Git before, [perform some minimal configuration first](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). At the very least, set up your name and e-mail address:

    $ git config --global user.name "John Doe"
    $ git config --global user.email johndoe@example.com

Also, set short names for the most useful git commands you type most often

    $ git config --global alias.co checkout
    $ git config --global alias.br branch
    $ git config --global alias.st status

You may go fancy and modify your `PS1` shell variable so that it includes literally `$(__git_ps1 "[%s]")`. This command will turn into Git branch name and uncommitted file markers. I have this in my `~/.bashrc`:

```bash
PS1='\[\033[00;32m\]\u@\h\[\033[0m\]:\[\033[00;33m\]\w\[\033[01;36m\]$(__git_ps1 "[%s]")\[\033[01;33m\]\$\[\033[00m\] '
export GIT_PS1_SHOWDIRTYSTATE=true GIT_PS1_SHOWSTASHSTATE=true
# fake __git_ps1 if git not installed
if [ "$(type -t __git_ps1)" == "" ]; then
  function __git_ps1() { :; }
fi
```

# The User Workflow

Set up your repository and the working directory with this command:

    kkm@yupana:~$ git clone https://github.com/kaldi-asr/kaldi.git --branch master --single-branch --origin golden
    Cloning into 'kaldi'...
    remote: Counting objects: 51770, done.
    remote: Compressing objects: 100% (8/8), done.
    remote: Total 51770 (delta 2), reused 0 (delta 0), pack-reused 51762
    Receiving objects: 100% (51770/51770), 67.72 MiB | 6.52 MiB/s, done.
    Resolving deltas: 100% (41117/41117), done.
    Checking connectivity... done.
    kkm@yupana:~$ cd kaldi/
    kkm@yupana:~/kaldi[master]$

Now, you are ready to configure and compile Kaldi and work with it. Once in a while you want the latest changes in your local branch. This is akin to what you usually did with `svn update`. But please first let's agree to one thing: you do not commit any files on the master branch. We'll get to that below. So far, you are only using the code. It will be hard to untangle if you do not follow the rule, and Git is so amazingly easy at branching, that you always want to do your work on a branch.

    kkm@yupana:~/kaldi[master]$ git pull golden
    remote: Counting objects: 148, done.
    remote: Compressing objects: 100% (55/55), done.
    remote: Total 148 (delta 111), reused 130 (delta 93), pack-reused 0
    Receiving objects: 100% (148/148), 18.39 KiB | 0 bytes/s, done.
    Resolving deltas: 100% (111/111), completed with 63 local objects.
    From https://github.com/kaldi-asr/kaldi
       658e1b4..827a5d6  master     -> golden/master

The command you use is `git pull`, and `golden` is the alias we used to designate the main replica of the Kaldi repository before.

# From User To Contributor

At some point you decided to change Kaldi code, be it scripts or source. Maybe you made a simple bug fix. Maybe you are contributing a whole recipe. In any case, your always do your work on a branch. Even if you have uncommitted changes, Git handles that. For example, you just realized that the `fisher_english` recipe does not actually make use of `hubscr.pl` for scoring, but checks it exists and fails. You quickly fixed that in your work tree and want to share this change with the project.

## Work locally on a branch 

    kkm@yupana:~/kaldi[master *$]$ git fetch golden
    kkm@yupana:~/kaldi[master *$]$ git co golden/master -b fishfix --no-track
    M       fisher_english/s5/local/score.sh
    Branch fishfix set up to track remote branch master from golden.
    Switched to a new branch 'fishfix'
    kkm@yupana:~/kaldi[myfix *$]$

So what we did here, we first _fetched_ the current changes to the golden repository to your machine. This did not update your master (in fact, you cannot pull if you have local worktree changes), but did update the remote reference `golden/master`. In the second command, we forked off a branch in your local repository, called `fishfix`. Was it more logical to branch off `master`? Not at all! First, this is one operation more. You do not *need* to update the master, so why would you? Second, we agreed (remember?) that master will have no changes, and you had some. Third, and believe me, this happens, you might have committed something to your master by mistake, and you do not want to bring this feral change into your new branch. 

Now you examine your changes, and, since they are good, you commit them:

    kkm@yupana:~/kaldi[fishfix *$]$ git diff
    diff --git a/egs/fisher_english/s5/local/score.sh b/egs/fisher_english/s5/local/score.sh
    index 60e4706..552fada 100755
    --- a/egs/fisher_english/s5/local/score.sh
    +++ b/egs/fisher_english/s5/local/score.sh
    @@ -27,10 +27,6 @@ dir=$3
    
     model=$dir/../final.mdl # assume model one level up from decoding dir.
    
    -hubscr=$KALDI_ROOT/tools/sctk/bin/hubscr.pl
    -[ ! -f $hubscr ] && echo "Cannot find scoring program at $hubscr" && exit 1;
    -hubdir=`dirname $hubscr`
    -
     for f in $data/text $lang/words.txt $dir/lat.1.gz; do
       [ ! -f $f ] && echo "$0: expecting file $f to exist" && exit 1;
     done
    kkm@yupana:~/kaldi[fishfix *$]$ git commit -am 'fisher_english scoring does not really need hubscr.pl from sctk.'
    [fishfix d7d76fe] fisher_english scoring does not really need hubscr.pl from sctk.
     1 file changed, 4 deletions(-)
    kkm@yupana:~/kaldi[fishfix $]$
    
Now you need to create a pull request to the maintaners of Kaldi, so that they can pull the change from your repository. For that, _your repository_ needs to be available online to them. And for that, you need a GitHub account

## One-time GitHub setup


    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    
    





 Maybe you even already have some uncommitted yet changes? This is ok, we'll handle that. 




kkm's notes to self:
* GitHub account
* Origin branch
* develop on branch
* subtract config changes to another branch
* pull request
* react on comments
* delete completed branches








# Advanced: User Workflow with config changes

It is very likely that you will change some files as needed for your local work. For example, files `egs/*/s*/cmd.sh` will be tailored to your configuration. You have an option to use Git to keep track of these local configuration changes for you, or another of making Git forget about the config files. 


You'll commit them to your `master` branch. Git gives you an option to keep your changes on top of `master`, just like uncommitted changes in Subversion live "on top" of your sandbox; just remember that in this workflow you are **not sharing the master branch with anyone**. We'll tell Git to always keep your local changes in the `master` branch on top of changes that you sync into it from the golden master branch.

    kkm@yupana:~/kaldi[master]$ git config branch.master.rebase true

Now we'll make some local configuration changes and commit them.

    kkm@yupana:~/kaldi[master]$ vim egs/librispeech/s5/cmd.sh
    kkm@yupana:~/kaldi[master *]$ git diff
    diff --git a/egs/librispeech/s5/cmd.sh b/egs/librispeech/s5/cmd.sh
    index 6395d96..db8e3c7 100644
    --- a/egs/librispeech/s5/cmd.sh
    +++ b/egs/librispeech/s5/cmd.sh
    @@ -24,7 +24,7 @@ export cuda_cmd="queue.pl -l gpu=1"
     #export mkgraph_cmd="queue.pl -q all.q@@servers -l ram_free=4G,mem_free=4G"
    
     #c) run it locally...
    -#export train_cmd=run.pl
    -#export decode_cmd=run.pl
    -#export cuda_cmd=run.pl
    -#export mkgraph_cmd=run.pl
    +export train_cmd=run.pl
    +export decode_cmd=run.pl
    +export cuda_cmd=run.pl
    +export mkgraph_cmd=run.pl
    kkm@yupana:~/kaldi[master *]$ git commit -a -m 'NOCOMMIT: My local config changes'
    [master 6169bac] NOCOMMIT: My local config changes
    1 file changed, 4 insertions(+), 4 deletions(-)

I like to add `NOCOMMIT` to changes that should not ever make their way back into the golden repository. Git ignores it, but if you see it where it should not be, something went wrong.

Now we'll just check the top 2 commits (one of them is yours, another is the last one on the main repo golden/master, as you can see).

    kkm@yupana:~/kaldi[master]$ git log --decorate -2
    commit 6169bac283c71118cf29112e99a9b4cd8535727f (HEAD, master)
    Author: kkm <kkm@smartaction.com>
    Date:   Fri Jul 24 12:05:17 2015 -0700
    
        NOCOMMIT: My local config changes
    
    commit 658e1b479083103d32575bd24076fae77dd835ad (golden/master, golden/HEAD)
    Merge: 6d2d5a3 0209f1b
    Author: Daniel Povey <dpovey@gmail.com>
    Date:   Thu Jul 23 16:04:35 2015 -0700
    
        Merge pull request #21 from nicolamontecchio/mac-build-fixes
    
        uni32_t to int64 when doing subtraction

So let's assume you compiled kaldi, prepared some data (a couple hours passed), trained a model (a few days more passed), and then at some point figured out that you need to get a recently committed fox to one of libraries, or maybe a new tool--so you need to get latest changes from the golden master to your master. This is as easy as

    kkm@yupana:~/kaldi[master]$ git pull golden
    remote: Counting objects: 148, done.
    remote: Compressing objects: 100% (55/55), done.
    remote: Total 148 (delta 111), reused 130 (delta 93), pack-reused 0
    Receiving objects: 100% (148/148), 18.39 KiB | 0 bytes/s, done.
    Resolving deltas: 100% (111/111), completed with 63 local objects.
    From https://github.com/kaldi-asr/kaldi
       658e1b4..827a5d6  master     -> golden/master
    First, rewinding head to replay your work on top of it...
    Applying: NOCOMMIT: My local config changes

Since we configured Git to keep your changes on top of the history, you see that your changes were explicitly reapplied to the branch after golden master changes were fetched. You can confirm that your change is still on top:

    kkm@yupana:~/kaldi[master]$ git log --decorate -2
    commit 312165166be3f2e970db33bc903802971823d062 (HEAD, master)
    Author: kkm <kkm@smartaction.com>
    Date:   Fri Jul 24 12:05:17 2015 -0700
    
        NOCOMMIT: My local config changes
    
    commit 827a5d62cd31cd726e6d1b417fb043b3c6fa9b9b (golden/master, golden/HEAD)
    Merge: 514e1ac 55c7917
    Author: Daniel Povey <dpovey@gmail.com>
    Date:   Fri Jul 24 11:54:07 2015 -0700
    
        Merge pull request #12 from jtrmal/irstlm-checks
    
        Irstlm checks

The second change is not what it was before, but the "most recent" one is still there. Git even allows you to "amend" the latest commit (see `git commit --amend`), so if you are tracking only configuration changes, you can always keep them in one single commit on the very top of the master. This is a bit of more advanced technique, but this is something easy to do with Git but impossible with subversion, so we thought we would at the least mention it.



# From User To Contributor

At some point you decided to change Kaldi code, be it scripts or source. Maybe you made a simple bug fix. Maybe you are contributing a whole recipe. In any case, do your work on a branch. 

kkm's notes to self:
* GitHub account
* Origin branch
* develop on branch
* subtract config changes to another branch
* pull request
* react on comments
* delete completed branches

