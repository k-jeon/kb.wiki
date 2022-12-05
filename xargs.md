## Name

xargs - build and execute command lines from standard input

## Synopsis

xargs [options] [command [initial-arguments]]

## Description

`xargs` reads items from the standard input, delimited by blanks (which can be protected with double or single quotes or a backslash) or newlines, and executes the command (default is `/bin/echo`) one or more times with any `initial-arguments` followed by items read from standard input. Blank lines on the standard input are ignored.

## Examples

Remove images:

```
docker images|grep niss|awk {'print $3'}|xargs docker rmi % --force
```
