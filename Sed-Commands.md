Sed = Stream EDitor

## Commands

### Simple Search and Replace

Whichever character after the 's' command is delimiter. In this case, we will use ':'.

e.g Search for 'foo' and replace with 'bar'. 
```
sed 's:foo:bar:' FILE_TO_CHANGE.txt
```

### Search and replace using Regular Expression

e.g This searches for strings that matches 'ABC_________,' and removes the comma. You can group the regex you want inside brackets '( )' and use them later using \1, \2, \n where n is the nth bracket

```
sed -E 's:(ABC)([^,]*)([,]):\1\2:' FILE_TO_CHANGE.txt
```

### Remove line

e.g This searches for all lines with 'foo' and removes the line
```
sed '/foo/d' FILE_TO_CHANGE.txt
```

### Remove nth line

e.g This removes the 4th line from the file
```
sed '4d' FILE_TO_CHANGE.txt
```

### Remove line i to line j

e.g This removes the 8th line all the way to the 12th line from the file
```
sed '8,12d' FILE_TO_CHANGE.txt
```

### Append after nth line

e.g This insert a line 'foo' after the 4th line
```
sed '$ foo' FILE_TO_CHANGE.txt
```

e.g This inserts a line 'foo' after the last line
## Notes

### Multiple changes in 1 command

Delimit using semicolons. ';'
e.g This removes the 4th line, and the 8th line until the 12th line from the file
```
sed '4d;8,12d' FILE_TO_CHANGE.txt
```

### Making changes to the file itself

The current examples to not modify the files itself. If you want to make an inline change, add a -i argument to the sed call.
```
sed -i '$ foo' FILE_TO_CHANGE.txt
```

e.g This changes FILE_TO_CHANGE.txt by changing all 'foo' to 'bar', and saves the original file to a backup file called FILE_TO_CHANGE.txt.aaaabak
```
sed -i.aaaabak 's/foo/bar/' FILE_TO_CHANGE.txt
```