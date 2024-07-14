In the `PCCbinaryBHexp` directory, in order to create a Python virtual environment and install the correct packages, run
```
python3 -mvenv .virtualenv
source .virtualenv/bin/activate
pip install -r requirements.txt
```
which is also documented in the file `python_environment.md`

Then to test whether it worked, run 

```
./binaryBHexp --q 1 --chiA 0.0 0.0 -0.0 --chiB 0.0 0.0 0.0
```
