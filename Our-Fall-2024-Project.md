Always feel free to come to Caltech group meetings! Tuesday 12 pm - 1 pm in [Cahill](https://www.google.com/maps/place/Cahill+Center+for+Astronomy+and+Astrophysics/@34.1356888,-118.1261064,15z/data=!4m2!3m1!1s0x0:0x53f2b4e67b2bc249?sa=X&ved=1t:2428&ictx=111) (also [online at this link](https://meet.google.com/tcr-kfpa-ewz) - you will need to use your `black-holes.org` account to sign in)

If you need to catch up on the learning check out our [learning page](https://github.com/mariaokounkova/IndependentStudy/wiki/Summer-2024)

Our main goal: Improve upon [binary black hole explorer](https://arxiv.org/abs/1811.06552) and make our visualizations look something like [this](https://www.youtube.com/watch?v=5AkT4bPk-00)

Setting up:
- Clone the [PCCbinaryBHexp](https://github.com/mariaokounkova/PCCbinaryBHexp) repo with ```git clone git@github.com:mariaokounkova/PCCbinaryBHexp.git``` (if you had it from the summer, just move your old one to another directory or rename it). Make a branch for yourself if you like! 
- Run the steps given in `README.md` to set up your virtual environment! (Note that you will need the GNU scientific library installed for some of the packages!)
- Run a test with 
```python3 Generate_Visualization_Data.py --q 1 --chiA 0 0 0 --chiB 0 0 0 --save_directory gw_strain_data```
to generate some data for a non-spinning, equal mass black hole merger

Our goals: 
- Note that `Generate_Visualization_Data.py` generates the arrays `points` and `values` for each frame, which is the set of $x$, $y$, $z$ coordinates and the gravitational wave strain $h$ at a given time. **Your goal is to use this data in a visualization software program to make cool movies!**
- Find a visualization software that you like! (Most scientific visualizations these days, including the movie linked above use [Paraview](https://www.paraview.org/)
- See the other `TODO:` items in `Generate_Visualization_Data.py`. These are places for you to change / add the code that you want. In particular, add in code to dump the `points` and `values` data for each frame into the correct format for your visualization software! 
- Update `Generate_Visualization_Data.py` with any efficiency and style changes you want!