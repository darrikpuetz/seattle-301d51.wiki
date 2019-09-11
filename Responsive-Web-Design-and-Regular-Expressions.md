#Responsive Web Design and Regular Expressions

https://cssgridgarden.com/
https://regexr.com/

A lot of information to see here, so I took some notes to come back to later.

grid-column-start - specifies where the grid starts
grid-column-end - specifies where the grid ends (set it to -1 to specify the first grid line from the right.)

grid-column-end: span 2; (instead of defining a grid item based on the start and end positions of the grid lines, you can define it based on your desired column width using the span keyword)

 grid-column: 2 / 4; will set the grid item to start on the 2nd vertical grid line and end on the 4th grid line.

four values separated by slashes: grid-row-start, grid-column-start, grid-row-end, followed by grid-column-end.
One example of this would be grid-area: 1 / 1 / 3 / 6;.

grid-template-columns doesn't just accept values in percentages, but also length units like pixels and ems. You can even mix different units together.

## Regex

### Anchors — ^ and $

^The        matches any string that starts with The -> Try it!
end$        matches a string that ends with end
^The end$   exact string match (starts and ends with The end)
roar        matches any string that has the text roar in it

### Quantifiers — * + ? and {}

abc*        string that has ab followed by zero
abc+        string that has ab followed by one or more c
abc?        string that has ab followed by zero or one c
abc{2}      string that has ab followed by 2 c
abc{2,}     string that has ab followed by 2 or more c
abc{2,5}    string that has ab followed by 2 up to 5 c
a(bc)*      string that has a followed by zero 

### OR operator — | or []

a(b|c)     matches a string that has a followed by b/c
a[bc]      same as previous

### Character classes — \d \w \s and .

\d   matches a single character that is a digit
\w   matches a word character 
\s   matches a whitespace character 

### Bracket expressions — []
[abc]            matches a string that has either an a or a b or a c 


