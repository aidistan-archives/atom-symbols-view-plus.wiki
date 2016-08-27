If exists, the *.ctags* file at the root of your project will be expected to contain a set of default options. Each line of the file is read as one command line parameter. See [CTAGS Manual](http://ctags.sourceforge.net/ctags.html#FILES) for more info.

**Note**: There are three option files that CTAGS read from, namely, from low priority to high priority:
- *$PROJECT_ROOT/.ctags* (if exists)
- *$PACKAGE_ROOT/lib/ctags-config* (options from `symbols-view`)
- *$PACKAGE_ROOT/lib/plus/ctags-config* (additional options)

Thus, you could not use *.ctags* to override any options provided by the latter two.
