The format for files is as follows
```yml
# This is a comment

# The empty line above will be ignored

# The line below is a value, whatever is on the right is stored
hello=15

# Meaning this is valid
text===this is some text==

# You can override keys by typing the key again with a new value
text===Some updated text==

# Numbers are automatically parsed to the smallest possible type
byte=2
short=192
int=200000
long=2000000000000

double=1E99
float=1.0

double=2.2d
float=2.2f

# Anything else is simply text
```