## Guide to flexbox 
https://css-tricks.com/snippets/css/a-guide-to-flexbox/

display- This defines a flex container; inline or block depending on the given value. It enables a flex context for all its direct children.

flex-direction - This establishes the main-axis, thus defining the direction flex items are placed in the flex container.

row (default): left to right in ltr; right to left in rtl
row-reverse: right to left in ltr; left to right in rtl
column: same as row but top to bottom
column-reverse: same as row-reverse but bottom to top

##Wrapping

nowrap (default): all flex items will be on one line
wrap: flex items will wrap onto multiple lines, from top to bottom.
wrap-reverse: flex items will wrap onto multiple lines from bottom to top.

## Justify

flex-start (default): items are packed toward the start of the flex-direction.
flex-end: items are packed toward the end of the flex-direction.
start: items are packed toward the start of the writing-mode direction.
end: items are packed toward the end of the writing-mode direction.

## Flexbox Froggy

justify-content: flex-end;
justify-content: center;
justify-content:space-around;
justify-content:space-between;

align-items: flex-end;
justify-content: space-around;

align-items: flex-end;

nowrap: Every item is fit to a single line.
wrap: Items wrap around to additional lines.
wrap-reverse: Items wrap around to additional lines in reverse.