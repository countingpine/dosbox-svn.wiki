Welcome to the dosbox-svn wiki!

# Broken git-svn-ids

The git-svn-id given in commits (e.g. http://svn.code.sf.net/p/dosbox/code-0/dosbox/trunk@1234) leads to a 404.

It's possible to find the files in the latest commit by browsing to http://svn.code.sf.net/p/dosbox/code-0/dosbox/trunk, but it's not clear how (or whether) you can still use a commit ID somehow.

What does work OK is https://sourceforge.net/p/dosbox/code-0/1234/.

If you have a browser extension such as [Redirector](https://einaregilsson.com/redirector/), you can rewrite the URL with something like `http://svn.code.sf.net/p/dosbox/code-0/dosbox/trunk@*` -> `https://sourceforge.net/p/dosbox/code-0/$1`.