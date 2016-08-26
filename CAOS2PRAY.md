# Notes
  Manual for CAOS2PRAY jv2.0.5 -- 2013-11-10

Since its creation, Jagent has supported an original format known as CAOS 2 PRAY.  C2P eases the burden of writing the PRAY template file for Creatures 3 and Docking Station agents.  Traditionally, the agent developer would have to write a separate pray.txt (pray source) file for each .agent[s] file they wanted to produce.  C2P allows the developer to add specially formatted comments to a CAOS file (cos). The Jagent PRAY engine in Monk can scan these and automatically convert them to a pray template to use in the Chunk PRAY file (.agent[s]).  To compile a C2P agent, the user simply drag-and-drops the .cos file onto Monk intstead of the .txt template file.


The syntax of a directive is one of these:
 1. `<command> <arg...>`
 2. `<tag name> = <integer value>`
 3. `<tag name> = "<string value>"`

Command arguments must be quoted if they include whitespace (otherwise Jagent will think of them as two separate args).

A Tag directive directly maps to a PRAY tag (ie, most of the stuff in a .txt PRAY template), except that there are some built-in aliases for some common tag names (eg, "desc" instead of "Agent Description").  These aliases are covered in the section "friendliness.nice" (which is the name of the file that stores them).  Note that, while the values must be escaped in quotes (if they are string values), the tag name need not be.  Command arguments need a special quoting syntax to include whitespace (see below), but tag names don't (and string tag values are always quoted).

A Command directive is more powerful than a Tag directive, as it can do any number of things as opposed to only affecting one tag.  The common syntax for commands is that there is a command name which is case insensitive, and a number of arguments whose position matters.  White space (' ', tab, nbsp, etc.) separates the command name from the arguments and the arguments from one another.  If you need to put whitespace in an argument, you can quote it.  Quoted arguments (which use "double-quotes") have an escape syntax for putting quotes in the argument, here are some examples.  And by the way, commands will never have spaces in them.
NB: The exact same syntax is used for string Tag values.

| Desired Argument            | What you write                   | Notes                                                                                                |
|-----------------------------|----------------------------------|------------------------------------------------------------------------------------------------------|
| `apple`                     | `apple`                          |                                                                                                      |
| `The "One"`                 | `"The \"One\""`                  | Actual intended quotes must be escaped they aren't misinterpreted as the end of the quoted argument. |
| `C:\Fun Agents`             | `"C:\\Fun Agents"`               | A lone `\` must be escaped, or it will be misinterpreted.                                            |
| `Help`                      | `Help`                           |                                                                                                      |
| `"Help"`                    | `"\"Help\""`                     | An argument which starts with a quote must use the quoted syntax, even if it uses no whitespace.     |
| `Something "new" every day` | `"Something \"new\"\nevery day"` | Newlines are the only special escaped character, with the classic escape of `\n`.                    |



## Non-directive semantic content
Currently, the CAOS rscr is the only part of the cos file that is scanned besides hash comments. (ie, *#)

See the remove script command for details.


### Command overview

| Command name      | # of Arguments | Brief Description                                                                                      |
|-------------------|----------------|--------------------------------------------------------------------------------------------------------|
| `Pray-File` (1)   | 1              | The preferred name of the output chunk file                                                            |
| `DS-Name` (1)     | 1              | The DS (DSAG) agent name                                                                               |
| `C3-Name` (1)     | 1 or 0         | The C3 (AGNT) agent name                                                                               |
| `<WXYZ>-Name` (1) | 1              | The WXYZ agent name (arbitrary block ids; eg, DSAG for DS agent, AGNT for C3, DSGB for Garden Box ;D ) |
| `Depend` (n)      | *              | Specifies dependencies without inlining them                                                           |
| `Inline` (n)      | 2 or 1         | Brings a file inline when compiling                                                                    |
| `Attach` (n)      | *              | Specifies dependencies and inlines them                                                                |
| `Link` (n)        | *              | Specifies other caos scripts to include                                                                |
| `rscr` (1)        | 1              | Specifies the file name of the remove script                                                           |

+ (1) means only one occurrence is allowed (and possibly only one in a whole group!)
+ (n) means any number of occurrences (including 0) are allowed
+ '*' means 'any number of arguments'


### Command details
#### `Pray-File`
 + Note that you must include the extension (eg, .agents / .agent)
  
#### `DS-Name`
#### `C3-Name`
#### `<WXYZ>-Name`
These specify the name of the agent block (which also is what appears in the Creator).  As you know from normal pray format, they must be different.  A common approach is to simply append " C3" or " DS" to the other name.

Since this is so common, if DS-Name is given but C3-Name has no arguments, Jagent will assume you meant `<the ds name>+" C3"` for the C3 name.

At least one of these must be present; if DS-Name is not, then there will be no DSAG block (which shows up in the DS agent injector room), and if C3-Name is not there will be no AGNT block (which shows up in the C3 creator and C3-mode in the DS injector).

Currently there is no difference in the resultant pray blocks other than the ID ("AGNT" vs. "DSAG")

In version 2.0.4, support for arbitrary pray tag block ids was added, making 'DS-Name' a shortcut for 'DSAG-Name' and 'C3-Name' a shortcut for 'AGNT-Name'; this allows for novel injection systems, such as Garden Box (DSGB-Name).  :>

 + Note: if you use the manual one, it will preserve your case (unlike the shortcuts; ie, "dS-nAmE" -> "DSAG", but "dSAg-nAmE" -> "dSAg"); I don't know what the engine will do with different-case block ids, but probably best just to stick with uppercase XD
 + Any number of different block ids can be used, but only one of each of course (no duplicates); this includes shortcuts (eg, you can't give both "DS-Name" and "DSAG-Name", just like you can't give multiple "DS-Name"s or "DSAG-Name"s)  :>
  
  
### Inlines and Dependencies
There are really two separate concepts here, Dependencies and Inlines.  Inline files are complete files that are actually embedded within the PRAY chunk file (eg, .agents).  Upon injection, some of these files are extracted and placed into the various folders if there is not already one of the same filename.  To figure out which files are needed, the engine uses Dependencies.  Each agent [block] has a fixed number of dependencies.  Each dependency has a category number and a name; the category specifies which resource subfolder the dependency lives in (eg, Sounds/, Images/, Body Data/, etc.) and the name is simply the filename.  When the engine processes a dependency, it first looks in the subfolder, if the dependency file is not found there, it looks at the inline files for the agent (by basename).  A matching inline file will then be extracted into the specified subfolder and the dependency is considered met.  If no file is found in either the subfolder or the inlines, injection fails softly (ie, the injector nicely displays an error rather than the engine crashing).
    
Note that dependencies can point to a file that is not inline so as to ensure that some [presumably] core file is present before injecting the agent.
  
  
### Links
Small agents may fit easily into a single small .cos file but larger agents or compound scripts (scripts that define the code for more than one species) should be broken up for maintainability and readability.  This is supported in CAOS2PRAY via the "Link" command.  Each link command may have any number of arguments, and there may be any number of commands; it doesn't matter, they're all merged together in the end.  Although the pray.txt supports having more than one script with "Script  Count" and "Script "#, I, RProgrammer, have found that the Engine seems to be somewhat allergic to multiple scripts per pray block, so CAOS2PRAY takes advantage of the leniency of CAOS and simply concatenates them all together, since well-formed caos code should be indifferent to this behavior.
 + NB: Jagent performs this caos concatenation for `pray.txt` templates as well.
  
### Remove scripts
A remove script can be specified in one of two ways:
 1. You use the `rscr` command described herein
 2. You include a CAOS `rscr` script which is scanned by CAOS2PRAY and automatically used for the value of the "Remove script" PRAY tag.
      
1 takes precedence over 2 (ie, if you use the command, the script's CAOS remove script is ignored).
    
The argument of the C2P remove script command references a file in the project folder.  The contents of this file will be used as the remove script for the agent.



### Limitations
 + Though two blocks may be created for C3 and DS, they correspond to one 'agent'.  CAOS2PRAY currently does not support multiple-agent pray files.  If you really want this feature, email RProgrammer at rprogrammer@gmail.com and be thinking of what the syntax should look like in the .cos file. (eg, how would it differentiate between blocks?  Indentation?  Opening closing `{brackets}`, `<tags>` ?)
 + Linked sub-scripts are not parsed by C2P; again, if you really want this, email RProgrammer and think/discuss it with other members of the community.
    (eg, what would the point of this be except for a block-per-file,
    should it include wildcard Links?  should it include recursive links, etc.)
 + Tags cannot include trailing whitespace, leading whitespace, nor `=` characters.



### Quirks
 + No directives are recognized after an rscr CAOS meta-command even if it has a closing `endm` meta-command.
 + Links may not link to cos files in a higher directory (for security reasons)
