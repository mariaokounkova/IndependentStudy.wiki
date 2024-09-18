## Getting the code

We'll first want to get our version of the code at https://github.com/mariaokounkova/PCCbinaryBHexp

You can clone the repository with 
```
git clone git@github.com:mariaokounkova/PCCbinaryBHexp.git
```
to update any code, go into the repository and do 
```
git pull -r
```

## Setup

In the `PCCbinaryBHexp` directory, in order to create a Python virtual environment and install the correct packages, run
```
python3 -mvenv virtualenv
source virtualenv/bin/activate
pip install -r requirements.txt
```
which is also documented in the file `python_environment.md`. You may need to downgrade your python version in order to do get the surrogate `NRSur7dq2` code reqs to install. If `NRSur7dq2` fails, try running pip through python3: 

You may get an error when installing about gsl, meaning that you don't have the GNU Scientific Library installed. On OSX, we can do this using [homebrew](https://brew.sh/), first installing homebrew and then running `python3 -m pip install -r requirements.txt`.

```
brew install gsl
```

We'll need to install [ffmpeg](https://ffmpeg.org/) and ensure that it's in our PATH. This can be done either from the website, or from packages like homebrew. Optionally, you can download the binary from the website, and move the executable into `virtualenv/bin` 

Once you have an executable, you have the option to move it into the bin directory of the virtual environment, in `PCCbinaryBHexp/virtualenv/bin` 

To test your environment, do 
```
python3 simple_test.py
``` 

Then to test binary black hole explorer, run 
```
python3 simple_binaryBHexp.py --q 1 --chiA 0.0 0.0 -0.0 --chiB 0.0 0.0 0.0 --save_file test.mp4
```
which should create a movie file named test.mp4, but we'll need to update the code and make changes as it generates errors

## Modifying the code

In order to make modifications to the code, you'll want to make your own branch for development, which can be done (in the code directory) with 

```
git checkout -b your_branch_name
```

Then in the future you can push your branch to github with 
```
git push -u origin your_branch_name
```
