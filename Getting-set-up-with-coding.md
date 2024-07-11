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

Certainly! Here's a shorter guide focused on finding words in files and filenames using `find` and `grep`:

### Finding Words in Files and Filenames

#### Using `find`:

1. **Search for Words in Filenames:**

   ```sh
   find . -type f -name "*keyword*"
   ```

   Replace `keyword` with the term you're searching for in filenames.

2. **Search for Words in Files:**

   ```sh
   find . -type f -exec grep -H "pattern" {} +
   ```

   Replace `"pattern"` with the word or pattern you want to search for within files.

#### Using `grep`:

1. **Search for Words in Files:**

   ```sh
   grep -r "pattern" directory
   ```

   Replace `"pattern"` with the word or pattern you want to search for within files.

### Example Usage:

- **Find files containing the word "example" in filenames:**

  ```sh
  find . -type f -name "*example*"
  ```

- **Search for the word "important" in all files within the current directory and its subdirectories:**

  ```sh
  grep -r "important" .
  ```

This concise guide should help you quickly find words in both filenames and files themselves using `find` and `grep` commands in Unix-like systems.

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


## Installing python libraries

Using [pip](https://pypi.org/project/pip/)!

Try
```
pip3 install --user matplotlib
```
in the terminal! (or maybe `pip` instead of `pip3`)

and then try

```
pip3 install --user numpy
pip3 install --user scipy
```

Make sure we have the libraries installed by adding, for example
```
import matplotlib
```
in your hello.py file and running it, or trying to import from an interactive python environment. 

## Setting up with a text editor

Some nice programs to use to write and edit code! 

Sublime: [Download](https://www.sublimetext.com/) with a nice graphical user interface. Also, there's PyCharm, Eclipse, Atom, and XCode, among others.

You can also go old school and use `vim` 
Here’s a short introduction to Vim:

### Starting Vim

1. **Open a Terminal:**
   - On Windows, you can use Git Bash, PowerShell, or Command Prompt.
   - On macOS or Linux, open your terminal.

2. **Launch Vim:**
   - Type `vim` followed by the name of the file you want to edit (or just `vim` to create a new file):
     ```sh
     vim filename.txt
     ```

### Basic Modes

Vim operates in several modes, the most important of which are:

1. **Normal Mode:**
   - This is the default mode for navigation and manipulation.
   - Press `Esc` to ensure you are in Normal mode.

2. **Insert Mode:**
   - Used for inserting text.
   - Enter Insert mode by pressing `i`.
   - Exit Insert mode and return to Normal mode by pressing `Esc`.

3. **Command-Line Mode:**
   - Used for executing commands like saving and exiting.
   - Enter this mode by typing `:` while in Normal mode.

### Basic Commands

Here are some essential commands to get started:

1. **Navigating:**
   - `h`, `j`, `k`, `l` - Move left, down, up, and right, respectively.
   - Arrow keys also work for navigation.

2. **Inserting Text:**
   - `i` - Enter Insert mode before the cursor.
   - `a` - Enter Insert mode after the cursor.
   - `o` - Open a new line below the current line and enter Insert mode.

3. **Deleting Text:**
   - `x` - Delete the character under the cursor.
   - `dd` - Delete the entire current line.

4. **Undo and Redo:**
   - `u` - Undo the last action.
   - `Ctrl + r` - Redo the undone action.

5. **Saving and Exiting:**
   - `:w` - Save the file.
   - `:q` - Quit Vim.
   - `:wq` - Save and quit.
   - `:q!` - Quit without saving.

### Example Workflow

1. **Open a File:**
   ```sh
   vim example.txt
   ```

2. **Enter Insert Mode and Add Text:**
   - Press `i` to enter Insert mode.
   - Type some text, e.g., "Hello, Vim!".
   - Press `Esc` to return to Normal mode.

3. **Save the File and Quit:**
   - Press `:` to enter Command-Line mode.
   - Type `wq` and press `Enter` to save and quit.

### Getting Help

Vim has built-in help that can be very useful:

- **Open Help:**
  ```sh
  :help
  ```
- **Get Help on a Specific Topic:**
  ```sh
  :help topic
  ```

## Setting up with git

Check whether you have git by doing 

```
git
```

In your terminal and seeing if help text comes up


## Setting up ssh keys

# Configuring your secure shell (SSH) 
To access the SpEC source code (as well as the computer clusters to run it on), you will need to use the "secure shell", or SSH.  Assuming you are running Linux or Mac OS X on your laptop or workstation, SSH should already be installed.  

## Create your keypair
_If you already have an SSH keypair, skip to [Share your public key](#share-your-public-key)._

To start using SSH, generate a keypair as follows (replacing the placeholder `<email-address>` with your own information)
```
cd ~/.ssh
ssh-keygen -t rsa -C "<email-address>"
```

This will ask for a passphrase, which is just a long password where spaces are allowed.  You won't have to type it more than once per day, so make it good and long.  **Do not leave it blank!**

When the program finishes, it will have created two files: `~/.ssh/id_rsa` and `~/.ssh/id_rsa.pub`.  The first one is your **private key**.  This you should keep private. Don't copy it elsewhere ever!  The second file is your **public key**.  This is what you will give to the administrators of any systems you would like to use.

You should have a separate private key (generated by ssh-keygen as above) on every machine where your fingers are physically touching the keyboard (your desktop, your laptop), but **you should not create a private key on (or copy a private key to) any remote machine**.

## Share your public key
Now that you have an SSH keypair [Follow these instructions to add you public ssh key to your GitHub account.](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) You can add multiple keys to your account.










