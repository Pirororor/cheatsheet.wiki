# Sed Commands

Sed = Stream EDitor

## Simple Search and Replace

Whichever character after the 's' command is delimiter. In this case, we will use ':'.

e.g Search for 'foo' and replace with 'bar'. 
```
sed 's:foo:bar:' FILE_TO_CHANGE.txt
```

## Search and replace using Regular Expression

e.g This searches for strings that matches 'ABC_________,' and removes the comma. You can group the regex you want inside brackets '( )' and use them later using \1, \2, \n where n is the nth bracket

```
sed -E 's:(ABC)([^,]*)([,]):\1\2:' FILE_TO_CHANGE.txt
```

## Remove line

e.g This searches for all lines with 'foo' and removes the line
```
sed '/foo/d' FILE_TO_CHANGE.txt
```

## Remove nth line

e.g This removes the 4th line from the file
```
sed '4d' FILE_TO_CHANGE.txt
```

## Remove line i to line j

e.g This removes the 8th line all the way to the 12th line from the file
```
sed '8,12d' FILE_TO_CHANGE.txt
```

## Remove line i to line j, and nth line

e.g This removes the 4th line, and the 8th line until the 12th line from the file
```
sed '4d;8,12d' FILE_TO_CHANGE.txt
```