# I/O Redirecting

Resources =>
  - https://web.archive.org/web/20220629044814/http://bencane.com:80/2012/04/16/unix-shell-the-art-of-io-redirection/
  - https://www.rozmichelle.com/pipes-forks-dups/

## '>' to redirect a command to standard output or stdout
  - send a file path to a file
  - command to a file
## '>>' to append rather than re-write 

## File Descriptor (FD) -> Number describing a communication channel in Linux
  - FD0: Stdint
  - FD1: Stdout => echo hi 1> asdf
  - FD2: Stderr => /challenge/run 2> errors.log

  - Chain FD's together for filtering
    ex. some_command > output.log 2> errors.log
    * takes some_command and puts it into output.log and any errors are redirected to errors.log

## '<' redirecting output to input
  ex. echo yo > message
      cat message => yo
      rev < message => oy

## 'grepping' 
  - Using '|' stdout from command goes left of pipe to right as stdint for command right of pipe
  - Can redirect stderr to stdout with => 2>& 1
      * then grep as normal stdout
