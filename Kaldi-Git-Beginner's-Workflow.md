Git is a distributed version control system. This means that, unlike Subversion, there are multiple copies of the repository, and the changes are transferred between these copies in multiple different ways explicitly, but most of the time one's work is backed by a single copy of the repository. Because of this multiplicity of copies, there are multiple possible _workflows_ that you may want to follow. Here's one we think best suits you if you just want to _compile and use_ Kaldi at first, but then at some point optionally decide to _contribute_ your work back to the project.

# First-time Git setup

If you have never used Git before, [perform some minimal configuration first](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). At the very least, set up your name and e-mail address:

    $ git config --global user.name "John Doe"
    $ git config --global user.email johndoe@example.com

Also, set short names for the most useful git commands you type most often

    $ git config --global alias.co checkout
    $ git config --global alias.br branch
    $ git config --global alias.st status

# The User workflow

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

Now, you are ready to configure and compile Kaldi. It is very likely that you will change some files as needed for your local work. For example, files `egs/*/s*/cmd.sh` will be tailored to your configuration. You'll commit them to your `master` branch. Git gives you an option to keep your changes on top of `master`, just like uncommitted changes in Subversion live "on top" of your sandbox; just remember that you are **not sharing the master branch with anyone**. We'll tell Git to always keep your local changes in the `master` branch on top of changes that you sync into it from the golden master branch.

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

The second change is not what it was before, but the "most recent" one is still there. Git even allows you to "amend" the latest commit (see `git commit --amend`), so if you are tracking only configuration changes, you can always keep them in one single commit on the very top of the master.

**NB:** to future-proof your work, if you commit code or script changes that are **not** local configuration changes, and potentially, even if very unlikely, may make their way back to Kaldi developers, do not mix them in a single commit with changes that pertain to your local configuration. Just commit them on your master separately in all cases. This is because working with discrete commits (_cherry-picking_ in Git terms) is very easy in Git, but later pulling your sources apart line by line or applying patches by chunk is tedious and error-prone. In short, keep it organized from the very start.

# From User To Contributor

kkm's notes to self:
* GitHub account
* Origin branch
* develop on branch
* subtract config changes to another branch
* pull request
* react on comments
* delete completed branches

