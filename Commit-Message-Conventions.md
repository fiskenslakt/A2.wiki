```
<area>: <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

No line may exceed 72 characters! Read
[this](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
for general conventions.

### Subject line

The first line is the subject line. It contains a concise description of the
change. This should ideally be 50 characters or less.

Examples:
> choose: fix typos in docstring

> core: add reload command

#### Area

* one or two words which describe the location or scope of the change
* not limited to a concrete area
    * for example, can be "docstrings" if there is a revision for all
    docstrings
* default to capitalising the first word
    * if applicable, capitalise the same way as the thing to which it
    refers e.g. module all lowercase, class upper camel case, etc.

#### Subject

* use the imperative, present tense
    * the commit message describes what will happen if that commit is applied
    * "fix", not "fix" nor "fixes"
* do not capitalise the first letter
* no full stop (period) at the end

### Body

* optional section
* use imperative, present tense
* describes contrasts with previous behaviour
* describes motivations for the change

###  Footer

* [reference](https://help.github.com/articles/closing-issues-using-keywords/)
any issues the commit closes here
* use the "Closes" keyword exclusively
* in the case of multiple issues, separate them by a comma