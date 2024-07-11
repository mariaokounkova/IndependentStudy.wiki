## Getting a shell environment

We'll be doing a lot of coding in a shell (or "terminal" environment), which on OSX can be found as "Terminal" and on Windows as [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/). Here are some useful commands, which we'll practice together once we have everyone's shell set up! 

1. **`ls`** - Lists files and directories in the current directory.
   ```bash
   ls
   ls -l  # Long format listing
   ls -a  # Include hidden files
   ```

2. **`cd`** - Changes the current directory.
   ```bash
   cd /path/to/directory
   cd ~  # Go to home directory
   cd .. # Go up one directory level
   ```

3. **`pwd`** - Prints the current working directory.
   ```bash
   pwd
   ```

4. **`cp`** - Copies files or directories.
   ```bash
   cp source_file destination_file
   cp -r source_directory destination_directory
   ```

5. **`mv`** - Moves or renames files or directories.
   ```bash
   mv old_name new_name
   mv file /path/to/destination
   ```

6. **`rm`** - Removes files or directories.
   ```bash
   rm file
   rm -r directory
   ```

7. **`mkdir`** - Creates a new directory.
   ```bash
   mkdir new_directory
   ```

8. **`echo`** - Prints text to the terminal or writes to a file.
   ```bash
   echo "Hello, World!"
   echo "Hello, World!" > file.txt
   ```

9. **`cat`** - Concatenates and displays file content.
   ```bash
   cat file.txt
   ```

These commands provide a good starting point for navigating and managing files in a Unix-like operating system using the terminal. (In addition to the Terminal on OSX, I also like to use [ITerm2](https://iterm2.com/))

_At this point, put in your resume / CV that you are familiar with Unix and bash shell_

## Setting up Python

To check whether you already have Python installed, try typing
```
python3
``` 
in your terminal! If you don't have Python, we'll need to [install it](https://www.python.org/downloads/).

Then we'll practice doing a "hello world" program in Python, with
```
python3
>>> print("Hello")
```
which should print "Hello" :)

## Setting up with a text editor



## Setting up ssh keys

To set up your ssh, following [the instructions here](https://github.com/sxs-collaboration/spec/wiki/Configure-your-secure-shell) for "Create your keypair" and "Share your public key" (stop at "Configuring ssh", which we'll do after we've discussed vim. 











