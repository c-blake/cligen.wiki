Zsh includes a large selection of parsers to support auto completion for a variety of commands. Common GNU tools with a 'standardized' `-h/--help` interface normally use the `_gnu_generic` completion module.

Unfortunately, when using `cligen`'s colored help output including ANSI SGR color escape sequences, it breaks. At least as of Zsh version 5.9 this can be easily worked around by disabling the `cligen` color escape sequences in the context of the help parsing.

To do so, we need to define a custom completer. For the sake of explanation, assume your Zsh setup contains a `~/.zsh` directory with a `~/.zsh/completions.zsh` customization file (this assumes this file is sourced from e.g `~/.zshrc` of course). Create a directory for the location of any additional custom completers, `~/.zsh/completers/`, in which we place the following `_cligen` file:

```zsh
# For cligen commands (which follow the GNU -h/--help style), disable color output in the context
# of `_gnu_generic`:
NO_COLOR=1 _gnu_generic
```

We make use of setting the [NO_COLOR](https://no-color.org/) environment variable (supported by `cligen`) to disable the color escape sequences in the context of the `_gnu_generic` call only.

Then, in `~/.zsh/completions.zsh` all we need to do, is to `autoload` this file and add the `_cligen` completer to our default completions. A basic `~/.zsh/completions.zsh` file might look like:

```zsh
autoload -U compinit && compinit 
# load the custom completer
autoload -Uz ~/.zsh/completers/_cligen

## list of completers to use, extend by custom `_cligen` completer
zstyle ':completion:*::::' completer _expand _complete _cligen
```

With this done and Zsh restarted, you should get a nice list of possible completions when typing `foo -<TAB>`, for example:

```
> write_attribute - # press TAB after dash
--dtype        -d  -- string REQUIRED set dtype
--f            -f  -- string REQUIRED set f
--help         -h  -- print this cligen-erated help
--help-syntax      -- advanced- prepend,plurals,..
--key          -k  -- string REQUIRED set key
--obj          -o  -- string REQUIRED set obj
--val          -v  -- string REQUIRED set val
```

(For commands with custom help strings for each option, they would appear of course)
Completion of individual options should work as expected, including filtering to remaining matching (e.g. for multiple options starting with `--o*` typing `-o<TAB>` only lists the remaining.

### Completion for old versions of Zsh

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