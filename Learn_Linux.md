# Linux Basics - Commands

## diff => compares two files line by line and shows the difference between them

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


## find => searches the file system on a computer to look for files or directories 
  - search criteria default matches every file
  - search location default is the current working directory "."

'-name' flag searches by name 

ex:
  find [criteria] [location]

  find -name [criteria]
  find / -name [criteria]

## "ls" or listing command
- "-" => file
- "d" => dricetory
- "l" => symbolic link - points to a file or directory
- "p" => named pipe - FIFO
- "c" => character device file - hardware device (microphone) producing or receiving data
- "b" => block device file - hardware device that stores and loads blocks of data (hard drive)
- "s" => unix socket - local network connection encapsulated in a file

## "ln" the linking command
  ln -s [Target] [Link_Name] <- symbolic/soft link
    - relative paths
  ln [Target] [Link_Name] <- hard link
    - absolute paths
  
## MAN Pages
- Search with '/' and backward search with '?'
  * 'n' to go to the next and 'N' to go to previous result
- 'help' looks up built-in's
