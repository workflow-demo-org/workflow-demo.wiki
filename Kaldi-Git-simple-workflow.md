Git is a distributed version control system. This means that, unlike Subversion, there are multiple copies of the repository, and the changes are transferred between these copies in multiple different ways explicitly, but most of the time one's work is backed by a single copy of the repository. Because of this multiplicity of copies, there are multiple possible _workflows_ that you may want to follow. Here's one we think best suits you if you just want to _compile and use_ Kaldi at first, but then at some point optionally decide to _contribute_ your work back to the project.

First-time Git setup

If you have never used Git before, [perform some minimal configuration first](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). At the very least, set up your name and e-mail address:

    $ git config --global user.name "John Doe"
    $ git config --global user.email johndoe@example.com

Also, set short names for the most useful git commands you type most often

    $ git config --global alias.co checkout
    $ git config --global alias.br branch
    $ git config --global alias.st status

The User workflow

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

Now, you are ready to configure and compile Kaldi. It is very likely that you will change some files as needed for your local work. For example, files `egs/*/s*/cmd.sh` will be tailored to your configuration.