# "Night Mode" and "Day Mode"
If one color theme/scheme works for you then you can just define it all in `~/.config/cligen` and be done.  If not, the idea of `$LC_THEME` helps.  (Any variable name works, really.)

E.g., I have, on one Unix desktop, terminals w/both light & dark background colors with supporting color alias files (["day mode"](https://github.com/c-blake/cligen/wiki/lightBG) & ["night mode"](https://github.com/c-blake/cligen/wiki/darkBG)).  If `~/.config/cligen/config` does an `[include__LC_THEME]` then the default `cligen/clCfgInit` and `cligen/clCfgToml` parsers both merge the file `~/.config/cligen/$LC_THEME` (or merge an absolute path if `$LC_THEME` starts with `'/'`).  This environment-sensitive level of indirection for color definition is all that's needed to support related schemes.  All you need to do is arrange for your terminal environment to have `LC_THEME` set correctly, e.g. two wrapper scripts that do `LC_THEME=lightBG xterm -bg white -fg black` and `LC_THEME=darkBG xerm -bg black -fg white`.

E.g., I find false color heat map/rainbow schemes easy to remember.  So, defining colors = "fhue5 = RED" in a dark bkgd file and colors = "fhue5 = red" in a light bkgd file allows me to use "fhue5" in a pair of "conceptually" similar color schemes in two different modes, each getting a nice "red" for each background.

# ssh interactions
`ssh` (up to recent versions) *by default* propagates any `LC_*` environment var.  So, if I set `LC_THEME=darkBG` in the shell environment of a dark terminal, this will be inherited and even sent to remote hosts across `ssh` as long as my remote `~/.config/cligen/` is set up correctly.  

Recent `sshd` versions specifically white list each `LC_` name.  So, server admins must add `AcceptEnv LC_THEME` to `/etc/ssh/sshd_config` or if admin access is unavailable you can hijack any by-default-propagated-but-elsewise-unused name, e.g. `LC_PAPER`, since printing may be very
unlikely.  (You can always set a local `LC_THEME` based on the client `LC_PAPER` & then fix/unset `LC_PAPER`.) The above is all a lot of words for ultimately a very simple mechanism.