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

1st Try, I really do not know what `cvsimport` is doing.  It takes ages and hundred of thousands `fork()`s to run:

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

FAIL! Due to this `i18n.commitencoding` - no trace why and where the problem sits, so the result is plain garbage.