# FAQ

WTF? Why?

- Because I needed it at GitHub.

But there are many others already on GitHub!

- I was not satisfied by any.
- See https://xkcd.com/927/

What is different with this here?

- `master` strictly follows upstream CVS
- It uses AUTHORS correctly
- "reproducibility" is guaranteed, so you can do the exact same thing at home and create the `master` branch with all SHAs intact

Reproducibility?

- Never trust anything, which cannot be exactly (bitwise) reproduced at home in a clean room environment.  This must be true now and in future, even in 1 billion years.  (Besides, this is nothing new to Math or Physics.  IT shall be science and not esoteric, right?  So why is reproducibility ignored for IT?)
- This is likely the most crucial thing in IT, ever.  Also this is exactly the `git` way (just one single SHA authenticates everything.  Well, you can argue, that `git` is insecure because SHA is insecure.  But it still is the best we have for now).
- 'nuff said to things like Maven, Bower and, perhaps, Gradle (most Gradle build use Maven repositories, right?).  Ever tried to reproduce something some years later?  Often you cannot even cleanly reproduce the same thing on the same machine just some microsecond later, because some FTP-Service (one of the requirements of the requirements of the ..) has gone out of business, used in some sub^20-package.  And absolutely no protection against evil changes to archived versions in such repos.  WTF?  How can anybody out there, with a sane mindset, even consider such a horribly designed thing?

How to reproduce?

- Create the repository like this:

      git confing --global i18n.commitencoding
      cat <<EOF >dietlibc.authors
      T.B.D.
      EOF
      git cvsimport -p "-Z9" -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

  With the right `dietlibc.authors` and the correct encoding you can exactly reproduce the `master` branch.
  (Sorry, FEFE, for hitting your server several times while testing how to do it right.)

# Log

## 1st Try

I really do not know what `cvsimport` is doing.  It takes ages and hundred of thousands `fork()`s to run:

```
git cvsimport -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc
Initialized empty Git repository in /home/tino/git/mirror2git/cvs/dietlibc/.git/
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Counting objects: 7957, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (7787/7787), done.
Writing objects: 100% (7957/7957), done.
Total 7957 (delta 5315), reused 0 (delta 0)
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Counting objects: 15588, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (10032/10032), done.
Writing objects: 100% (15588/15588), done.
Total 15588 (delta 11006), reused 7543 (delta 5315)
Warning: commit message did not conform to UTF-8.
You may want to amend it after fixing the message, or set the config
variable i18n.commitencoding to the encoding your project uses.
Counting objects: 18350, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (7070/7070), done.
Writing objects: 100% (18350/18350), done.
Total 18350 (delta 13026), reused 15296 (delta 11006)
```

FAIL! Due to this `i18n.commitencoding` - no trace why and where the problem sits, so the result is plain garbage.  And reading about `i18n.commitencoding` does not help much, either.

- How to apply this in this situation?
- Nope, I do not `git config --global i18n.commitencoding iso8851-1` or likewise for sure.  (I do not even know if this is the correct setting!)
- So this must be done after `git init`.  But how to do this with `git cvsimport`?  No option found for this.  Again.  Sigh.

Well, the only good thing with this is, that `git` isn't mute, as usual, but openly telling about this shit-in shit-out situation.  So at least you do not fall in the trap to assume that everything is OK until finding out otherwise some decades later.


## 2nd try

One sign of insanity is to repeat the same thing over and over and expect a different outcome.  Hence back off a bit and try some other approach.

`man git-cvsimport` shows a `-P <cvsps-output-file>`.  Nice idea.  So to experiment without beating FEFE's CVS server into death, I first gather the cvsps output and then do all experiments locally.  Afterwards redo it one again directly, just to see, if the result can really be reproduced.  Sounds like a plan.

So reading `man cvsps`.  WTF?  It does not enlighten me the slightest how to invoke it.  Really, not even a single bit!  So querying the omniscient trash heap (AKA Google).  Nothing.  Again, the information found even makes it worse.  All examples are either outdated or do not fit to my problem or version of `cvsps` (well, I only run "Ubuntu 16.04 LTS", which is far too ancient much too advanced at the same time!).  It's like the hydra.  You try to get rid of one problem and the only effect is, that you now have 2 problems.  Or more.

I even read http://www.oak.homeunix.org/~marcel/blog/2009/06/03/tracking-cvs-with-git-using-cvs2git but did not grok a single bit what was written there.  Well, I understand each word he has written, but I do not understand how to follow this example, how to invoke cvs2git correctly in that sense and so on.  Where is the log?  Where is an example session?  4 hours each day?  WTF?

Hence back of a second time and wrap cvsps.  Yeah, just let `git` tell us how to invoke this shit.

    a() { sudo mv -v --backup=t "$1" "$1.off"; }; a `which cvsps`
    echo $'#!/bin/bash\n\nprintargs "$@"; exit 1\n' > ~/bin/cvsps; chmod +x ~/bin/cvsps
    hash -r; which cvsps; cvsps

Looks nice (note that `printargs` is one of my programs just to dump an invocation):

    '/usr/bin/cvsps' -> '/usr/bin/cvsps.off'
    /home/tino/bin/cvsps
    uid	1000
    euid	1000
    gid	1000
    egid	1000
    arg0:	$'printargs'

OK, do it again, Sam:

    mkdir x; cd x; touch dietlibc.authors;
    git cvsimport -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

Huh, no, WTF?  Something is stealing `stdout` here (the idea behind `printargs` is to be able to reproduce the arguments like in `savedargs="$(printargs something 2>/dev/null)"`, so all diagnosics goes to `stderr` while the important part goes to `stdout` - which is missing in following output):

    uid	1000
    euid	1000
    gid	1000
    egid	1000
    arg0:	
    arg1:	
    arg2:	
    arg3:	
    arg4:	
    arg5:	
    arg6:	
    arg7:	
    arg8:	

But the fix is easy in that case:

    echo $'#!/bin/bash\n\nprintargs "$@" >&2; exit 1\n' > ~/bin/cvsps; chmod +x ~/bin/cvsps

Note that this also gives me the impression, that `cvsps` might output the export data to `stdout` - something which is not told in the manual page!  Reading the manpage again, carefully, reveals even a bigger WTF than before:

> --test-log <captured cvs log file>
>   for testing changes, you can capture cvs log output, then test against this captured file instead of hammering some poor CVS server

Well, yeah, you guess it, what's missing:  No word about what a `cvs log output` is, or how to capture this.  Really.  It just does not tell anything, not a single trace of information about this subject is present in the man pages.  Nor on the web.  Sigh.  (Nope, I do not want to be a Jedi, ever, even that everything seems to be use-the-source-luke and I am capable of using it.  I simply do not want to, because I do not think this is the right way to go.)
