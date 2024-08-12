This page is all about learning about git and github! 

First configure git in the terminal with 
```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

To make a new repository (a place where you version control a coding project), go to https://github.com/, and hit "new". Give your repo a name and a description, do Add a README file (this is where you can add code documentation), .gitignore is a useful way to tell git what files to ignore in the repository folder (not version control), and you can choose a license if you want (like MIT license which is popular for scientific software, or "None")

Then you'll have your new repository! It should have filed LICENSE (if you chose a license) and README.md in it so far! 

Now, on your computer, in your terminal, maybe in your home directory if you want, you can clone your code! On github, hit the button that says "<> Code", and then make sure you're on the SSH tab, and copy the URL (that looks like git@github.com:[your_account]/[your_repository_name]. Then clone your code with 

`git clone [the url you just copied]`

You'll need to enter the ssh password you set up (not your computer password). If it says `Receiving objects: 100%`, when we're all good! Now you should see a folder with your repository name! `cd` into the folder and check that your LICENSE and README.md files are there. You can see the hidden git files with `ls -a`

Type `git log` to see the list of commits, and your initial commit, and `git status` to show that so far, we have nothing to commit, like 

```On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Now let's make a sample hello world code file in this folder, like 

`print("Hello world!")` and name the file `hello.py`

Now, `git status` will tell you 

```
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.py

nothing added to commit but untracked files present (use "git add" to track)
```

Let's add our file to git by doing 
```
git add hello.py
```
which will now give with `git status`

```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   hello.py
```

Then to commit the file, do 

```
git commit
```
You'll be taken to a text editor in the terminal. On the first line, type something about the commit, and on the third line, add any info! 

Now `git log` should show you your initial commit and your new commit

Then do `git push` and see it be added to github! 

Now `git status` should be clean. 

Let's change our `hello.py` file with `print("Hello Universe!")` instead, and save it on your computer. 

Then do `git diff` to see how your changes differ from the last commit. Now type

```
git add hello.py
```

to add the file for committing, and then go through the `git commit` procedure again. Now `git status` should be clean and say we're 1 commit ahead of origin/main, so we can do 
```
git push
```
to add the changes to github 

Let's say I wanted to go back to saying `hello world` instead. Then I could do 
```
git checkout [the hash of the second commit]
```
in order to checkout that code version, and get back to the most recent code version with 
```
git checkout main
```


Now let's practice making a pull request for collaborative coding! Let's make a new branch with 
```
git checkout -b "goodbye"
```

Then make a change to the `hello.py` file, add it, commit it, and then do `git push`, which will require you to do `git push --set-upstream origin goodbye`