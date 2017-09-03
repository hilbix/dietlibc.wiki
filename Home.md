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
      git cvsimport -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

  With the right `dietlibc.authors` and the correct encoding you can exactly reproduce the `master` branch.
  (Sorry FEFE, for hitting your server several times while testing how to do it right.
  And I cannot use `-p-Z9` here, as this exposes a bug of `git cvsimport`.)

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

One sign of insanity is to repeat the same thing over and over and expect a different outcome.

Hence **back off a bit** and try some other approach.

`man git-cvsimport` shows a `-P <cvsps-output-file>`.  Nice idea.  So to experiment without beating FEFE's CVS server into death, I first gather the cvsps output and then do all experiments locally.  Afterwards redo it one again directly, just to see, if the result can really be reproduced.  Sounds like a plan.

So reading `man cvsps`.  WTF?  It does not enlighten me the slightest how to invoke it.  Really, not even a single bit!  So querying the omniscient trash heap (AKA Google).  Nothing.  Again, the information found even makes it worse.  All examples are either outdated or do not fit to my problem or version of `cvsps` (well, I only run "Ubuntu 16.04 LTS", which is far too ancient much too advanced at the same time!).  It's like the hydra.  You try to get rid of one problem and the only effect is, that you now have 2 problems.  Or more.

I even read http://www.oak.homeunix.org/~marcel/blog/2009/06/03/tracking-cvs-with-git-using-cvs2git but did not grok a single bit what was written there.  Well, I understand each word he has written, but I do not understand how to follow this example, how to invoke cvs2git correctly in that sense and so on.  Where is the log?  Where is an example session?  4 hours each day?  WTF?

Hence **back of a bit** a second time and wrap cvsps.  Yeah, just let `git` tell us how to invoke this shit.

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

Now we see:

    uid	1000
    euid	1000
    gid	1000
    egid	1000
    arg0:	$'printargs' 
    arg1:	$'--norc' 
    arg2:	$'-q' 
    arg3:	$'--cvs-direct' 
    arg4:	$'-u' 
    arg5:	$'-A' 
    arg6:	$'--root' 
    arg7:	$':pserver:cvs@cvs.fefe.de:/cvs' 
    arg8:	$'dietlibc'

Note that this also gives me the impression, that `cvsps` might output the export data to `stdout` - something which is not told in the manual page!  Reading the manpage again, carefully, reveals even a bigger WTF than before:

> --test-log <captured cvs log file>
>   for testing changes, you can capture cvs log output, then test against this captured file instead of hammering some poor CVS server

Well, yeah, you guess it, what's missing:  No word about what a `cvs log output` is, or how to capture this.  Really.  It just does not tell anything, not a single trace of information about this subject is present in the man pages.  Nor on the web.  Sigh.  (Nope, I do not want to be a Jedi, ever, even that everything seems to be use-the-source-luke today and I am capable of doing it!  I simply do not want to, because I do not think this is the right way to go.  All things shall be designed for non-Jedi in the first place.)

And, ah, before you perhaps find it out yourself:  Of course (or better: off course?) the next generation of `cvsps` (version 3) does no more support this option.  You get it.  No way to do things repeatedly, no way to reproduce things done once before.  Without any mercy `cvsps` version 3 exposes you to the full cruelty of the unimaginable endless faulty base named The Cloud, for now and all time.  No question, we're all doomed, for sure, if it stays this way, there is no way that mankind will survive until we stop to follow this road.  (No, I do no more wonder why nobody at `git` tried to update `git cvsimport` to `cvsps` version 3.)

So **back off a bit** a third time (OK, I stop counting here, gets tedious):

Now let's look in the source of `cvsps` version 2:  https://github.com/freedesktop/cvsps (Well, this one is as good as others, I think.)

- (Line 330)[https://github.com/freedesktop/cvsps/blob/1fbc5f1f95ecc8db2c9ff1197398b69106223068/cvsps.c#L330] shows, that the `cvs log output` is not what `--cvs-direct` reads from the `CVS` server.
- (Line 314)[https://github.com/freedesktop/cvsps/blob/1fbc5f1f95ecc8db2c9ff1197398b69106223068/cvsps.c#L314] shows, that it is some output of the forked `cvs` command.
- (Line 276)[https://github.com/freedesktop/cvsps/blob/1fbc5f1f95ecc8db2c9ff1197398b69106223068/cvsps.c#L276] finally shows, that the `cvs log output` apparently just is the output of `cvs rlog`.
- Bit (Line 1847)[https://github.com/freedesktop/cvsps/blob/1fbc5f1f95ecc8db2c9ff1197398b69106223068/cvsps.c#L1847] shows, that this is not quite everything.  There can still be some more `cvs` commands out there to retrieve things.

Sigh, so no way to use this:

- We cannot use `--test-log` with `--cvs-direct`, as, for some unknown reason, the author decided to mix how this is done in Lines 330 and 314.  You know, humans nature is very creative, so if there are 2 valid ways on how to do it, invent a 3rd one which is just plain crap.

- It would have been very easy to just write a cache from what `--cvs-direct` does and be able to re-use that.  But, again, nope, no way, this apparently would have been too easy, I think, so it's impossible to do that.

So **back off a bit** and try some other approach:

When not using `--cvs-direct`, it directly forks `cvs` (let's ignore that there are no checks if `snprintf()` truncated the buffer or not.  Note that `glibc` version of `snprintf` always ends the buffer with `NUL`, even that AFAIK neither C99 nor ANSI-C explicitly require this):

Now let's create a wrapper to `cvs` which caches the output of it.  It's as simple as that.  If at a later time the exactly same `cvs` command is seen again, then just dump the output again.  Nice, easy, convenient.  (Note that, of course, this easy wrapping fails with `cvsps` in version 3, as this always uses it's own `cvs` interpretation for optimization.  Well, I guess, somebody there did not understand what and why the Unix way was so successful over the decades and falls the same trap as Microsoft Windows, known as NIHIL - Not Invented Here Is Lousy - and thus dumping all the good things of the past, replacing them with bright and shiny polished up errors from the past.  Well done, right into the gaping abyss, to never return again.  Didn't I already said, that we are doomed?)

Luckily I already have such a thing, it's called `cached.sh`.  Just run `cached.sh command args..`, and it caches the output for later runs.  Hence change things this way:

    a() { sudo mv -v --backup=t "$1.off" "$1"; }; a /usr/bin/cvsps
    rm -f ~/bin/cvsps
    echo $'#!/bin/bash\n\nexec cached.sh /usr/bin/cvs "$@"\n' > ~/bin/cvs; chmod +x ~/bin/cvs

But wait!  Have you seen `--cvs-direct` above?  This means `cvsps` is instructed not to use `cvs`, so this must fail!  OK, we also need to wrap that, again (luckily `$PATH` is honored, so we can leave `/usr/bin/cvsps` where it is):

    echo $'#!/bin/bash\n\nARGS=(); for a in "$@"; do case "$a" in (--cvs-direct) ;; (*) ARGS+=("$a"); esac; done; printargs "${ARGS[@]}" >&2; exec /usr/bin/cvsps "${ARGS[@]}"' > ~/bin/cvsps; chmod +x ~/bin/cvsps

`bash` is definitively missing something like `@-=(--cvs-direct)` here ;)

Now try again:

    git cvsimport -p"-Z9" -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

Whoops, that fails?

    uid	1000
    euid	1000
    gid	1000
    egid	1000
    arg0:	$'printargs' 
    arg1:	$'--norc' 
    arg2:	$'-q' 
    arg3:	$'-Z9' 
    arg4:	$'-u' 
    arg5:	$'-A' 
    arg6:	$'--root' 
    arg7:	$':pserver:cvs@cvs.fefe.de:/cvs' 
    arg8:	$'dietlibc'
    
    bad usage: invalid argument -Z9

Let's check:

    $ cvsps -Z9
    bad usage: invalid argument -Z9
    $ cvsps -Z 9
    cannot determine CVSROOT

But

    git cvsimport -p"-Z 9" -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

also fails:

    uid	1000
    euid	1000
    gid	1000
    egid	1000
    arg0:	$'printargs' 
    arg1:	$'--norc' 
    arg2:	$'-q' 
    arg3:	$'-Z\0409' 
    arg4:	$'-u' 
    arg5:	$'-A' 
    arg6:	$'--root' 
    arg7:	$':pserver:cvs@cvs.fefe.de:/cvs' 
    arg8:	$'dietlibc'

    bad usage: invalid argument -Z 9

Apparently there is **a bug in `git cvsimport -p`**.  We can fix that in the `cvs` invocation.

    echo $'#!/bin/bash\n\nexec cached.sh /usr/bin/cvs -z9 "$@"\n' > ~/bin/cvs; chmod +x ~/bin/cvs

OK, now try again:

    git cvsimport -d :pserver:cvs@cvs.fefe.de:/cvs -A dietlibc.authors -C dietlibc -r cvs -k dietlibc

Which exposes a bug in my implementation of `cached.sh`:

    /home/tino/bin/cached.sh: line 20: /home/tino/.cache/cached/6b2/6b2262b8017abbe7dac899ace8ab5134-445ddff10cc0af6b6c5ff25f2302b2c8-d8b43f6125ba72bd8fd11884ab1b9ac9-5338b151154663bac9980b0f044518f2-5827b903e75de7b828b1f1c225ac442e-9b017020b9d48d433ec90c548e6b5c70-0e611e78bb01f972e43a59973f18b383-94a97906378077ed557b03d6b8673082.lock: File name too long

Another FAIL (well, due to myself), so I need to write a better caching method before doing this here.

For now I have to stop, because I am out of time and have to get elsewhere.

# 3rd Try

T.B.D.