## Getting a shell environment

We'll be doing a lot of coding in a shell (or "terminal" environment), which on OSX can be found as "Terminal" and on Windows as ____ .Here are some useful commands! 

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

These commands provide a good starting point for navigating and managing files in a Unix-like operating system using the terminal. 

## Setting up Python

To check whether you already have Python installed, try typing "python3" in your terminal! 

## Setting up ssh keys

To set up your ssh, following [the instructions here](https://github.com/sxs-collaboration/spec/wiki/Configure-your-secure-shell) for "Create your keypair" and "Share your public key" (stop at "Configuring ssh", which we'll do after we've discussed vim. 

## Vim tutorial

Before we ssh into wheeler, we'll need to edit our `.ssh/config` file. To edit files from the terminal, the easiest program to use is `vim`, which should be available on macs with xtools, and can be [added to windows](https://www.vim.org/download.php). 

[Here is a wonderful tutorial to get you started with vim](https://www.openvim.com/)

In terms of the commands we need to know, 
* `vim file_name` will open a file in vim
* Pressing `i` will get you into "INSERT" mode, where you can edit text (moving around with the arrow keys to start)
* Hitting `esc + : + w` will save your work get you our of "INSERT" mode and into "READ" mode. 
* `esc + : + x` will quit with saving the file
* `esc + : + q` will just quit
* `esc + : + q : !` will quit and not save your edits

Then there are more advanced commands, [available here](https://vim.rtorr.com/)










