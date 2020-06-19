Here is an example `${XDG_CONFIG_HOME:-$HOME/.config}/cligen/config`.
You probably also want [darkBG](https://github.com/c-blake/cligen/wiki/darkBG) and [lightBG](https://github.com/c-blake/cligen/wiki/darkBG) in the same directory.
```toml
# This is a Nim parsecfg config file
#[include__lightBG]  # Default to lightBG [fg][hue|HUE] defs, but
[include__LC_THEME] # ..clobber that default if LC_THEME set.

[color]
optKeys  = fhue5
valType  = fhue2
dflval   = NONE
#descrip  = fhue0
command = bold
#doc     = italic
#args    = underline

# How to render .rst/.md-like text style markup from `doc`/`help[param]`
[render]
singleStar = "italic     ; -italic"
doubleStar = "bold       ; -bold"
tripleStar = "bold italic; -bold -italic"
singleBQuo = "underline  ; -underline"
doubleBQuo = "inverse    ; -inverse"

[layout]
#rowSep  = "\n"   # Default is ""; "\n" => double-spaced
colGap  = 1      # colors make tighter format more tolerable
#minLast = 16    # This is the default
#cols    = "clOptKeys clValType clDflVal clDescrip" # This is the default

[syntax] # Changing can EASILY break cfg files|script-usage of programs!
#reqSep   = off  # This is the default
sepChars = "="   # Do not use Araq's weird : convention

[templates]
useHdr   = "Usage:\n  "
use      = "$command $args\n${doc}options:\n$options"
useMulti = """${doc}Usage:
  $command {SUBCMD}  [sub-command options & parameters]
where {SUBCMD} is one of:
$subcmds
$command {-h|--help} or with no args at all prints this message.
$command --help-syntax gives general cligen syntax help.
Run "$command {help SUBCMD|SUBCMD --help}" to see help for just SUBCMD.
Run "$command help" to get *comprehensive* help.${ifVersion}"""
```