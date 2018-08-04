# Code Style Guide

## PEP8 Python Code Style Guidelines

* Your should follow [PEP8](https://www.python.org/dev/peps/pep-0008/), however use your own discretion if following it makes your code ugly, especially when breaking up lines.
* You can use [this](http://pep8online.com/) online tool to check your code against PEP8 requirements. 
* You can also use [pycodestyle](https://github.com/PyCQA/pydocstyle) linter to have real time feedback in your editor. 

from `import this`:

"*Special cases aren't special enough to break the rules.  
Although practicality beats purity.*"

PEP8 should be followed closely, but not to your detriment.


## Commit message conventions

Specify the area you're working on and then add a brief subject/summary.

Examples:

`choose: fix typos in docstring`

`core: add reload command`


## Docstrings

Method defining the main command must have a descriptive docstring. This doscstring will be used in the `help` plugin. 

Example docstring:
```
"""= tag =
Create your own custom commands
usage    :: !tag [-a] [-d] [-u] [-l] [-L] [-s] [-i] [-k] [name] [-v] [value]
aliases  :: None
category :: Utilities
== Flags
-a/--add      :: Add new tag
-d/--delete   :: Delete tag based on tag ID
-u/--update   :: Update tag with new value based on tag ID
-l/--list     :: List all personal and server-wide tags
-L/--list-all :: List every tag in the database (STAFF ONLY)
-s/--server   :: Apply action to only server-wide tags
-i/--info     :: Get info on tags that are similar to <tagname> (user who created it, ID of tag, etc)
-k/--key      :: Denote following text will be ID of tag
-v/--value    :: Denote following text to be value of tag
== Arguments
name :: Denotes the name of the tag
value :: Denotes a string value of the tag
== Constraints
name  :: Must be <= 30 characters
value :: Must be <= 1992 characters
== Note
Staff are allowed to delete any tags that might be inappropriate or offensive in some way
== Add Examples
!tag -a foo -v bar `Add tag named foo with value bar'
!tag -a -s foo -v bar `Add server-wide tag named foo with value bar (STAFF ONLY)'
!tag -as foo -v bar `equivalent to example above'
== List Examples
!tag -l `List all your personal tags and server-wide tags'
!tag -ls `List only server-wide tags'
!tag -L `Lists every tag in the database (STAFF ONLY)'
== Info Examples
!tag -i o `Search all personal and server-wide tags with o in its name and return info'
!tag -si o `Search all server-wide tags with o in its name and return info'
== Update Examples (Be careful with these!)
!tag -u foo -v bar -k 42 `Updates name and value of tag with ID=42 to foo and bar respectively'
!tag -uk 42 foo -v bar `Equivalent to previous example'
!tag -u foo -k 42 `Only changes tag 42 name to foo (leaves value alone)'
!tag -u -v bar -k 42 `Only changes tag 42 value to bar (leaves name alone)'
== Delete Examples (Asks for confirmation first)
!tag -dk 42 `Marks tag 42 for deletion (You will be messaged a unique id to delete this tag)'
!tag -dk <unique id> `Deletes tag mapped to <unique id>'
"""
```
