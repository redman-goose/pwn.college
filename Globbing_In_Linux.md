# File Globbing

## Shell Expansion: 
https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html

## '*' Wildcard
- use it in file paths
  ex. /*/hacker => /home/hacker

## '?' Single-Character Wildcard
- only matches one character
  ex. file_? => file_a file_b
      file_?? => file_cc

## '[]' Subset of Matching Characters
- matches defined characters inside the square brackets
  ex. file_[ab] => file_a file_b
- can be used to find multiple file paths
  ex. /home/hacker/file_[ab] => /home/hacker/file_a /home/hacker/file_b

-- multiple globs can be done in one command line

## '!' or '^' Exclusionary Globbing
- if '!' or '^' is the first character in the [] then it will search for everything except has been passed to in the []
  ex. file_[!ab] => file_c

