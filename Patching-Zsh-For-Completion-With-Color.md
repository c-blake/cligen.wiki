Zsh's `_gnu_generic` builtin help parser-based completion facility does not (currently) sanitize help output to remove ANSI SGR color escape sequences.  This fixes that which may help you if you use [Color-themes-schemes](https://github.com/c-blake/cligen/wiki/Color-themes-schemes) and like TAB-completion to generate a menu of options:
```diff
diff --git a/Completion/Base/Utility/_call_program b/Completion/Base/Utility/_call_program
index 73f3ef6d2..3462b60ba 100644
--- a/Completion/Base/Utility/_call_program
+++ b/Completion/Base/Utility/_call_program
@@ -3,6 +3,8 @@
 local curcontext="${curcontext}" tmp err_fd=-1 clocale='_comp_locale;'
 local -a prefix

+export NO_COLOR=1
+
 if [[ "$1" = -p ]]; then
   shift
   if (( $#_comp_priv_prefix )); then
```
With that fix (I just toss this in my Gentoo `/etc/portage/patches/app-shells/zsh/`), you can (using the newer Zsh `compinit` system) have some file `_CG` or `_cligen` or whatever in your `$FPATH` that contains your favorite cligen-enabled commands:
```
#compdef dups dirq only fkindc
_gnu_generic
```
..and then say things like `dups --<TAB>` to (probably) get a nice completion list, maybe even with descriptive text after the option key names, but `dups -h` will still print a nicely colorized help table.  This can sometimes aid feature discoverability.

Of course, rather than patching the distribution `_gnu_generic`, you could also copy the needed bits that define `_gnu_generic` to be used by a `_cligen_dispatch`, make the above change in this renamed copy, and just use that instead in your `#compdef`.

{ Yes, it would be better to upstream something to Zsh using the [NO_COLOR](https://no-color.org/) convention `cligen` apps honor by default.  Let me know if you do that. :-)  The bash `complete -F _longopt` does not seem to require this, and shells like to compete with each other.  And color in terminals is pretty popular.  So, chances are high that a change like this would be accepted by the Zsh maintainers. }