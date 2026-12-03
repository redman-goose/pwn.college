# Linux Basics - Commands

diff => compares two files line by line and shows the difference between them

file1 =>
  hello
  world

file2 => 
  hello 
  universe

diff file1 file2
2c2 (line 2 changed)
< world (< => signifies what is being replaced)
_ _ _
> universe (> => signifies what is replacing it)

1a2 => after line 1 of file1 added the line2 of file2
