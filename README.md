# The Astronomer's Digital Toolbox

Exercise material for the self-study course *The Astronomer's Digital Toolbox* at Stockholm University: Jupyter notebooks for the Python part and a practice folder for the Linux part.
The binder will run in your browser

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/haakoan/digitaltoolboxcourse/main)

The first start can take a few minutes.

## Before you start: Binder does not save your work

Binder gives you a temporary computer in the cloud.

- The session shuts down after about 10 minutes without activity, and everything you changed is then lost.
- To keep your work, download the notebook before you leave: right-click the file in the file browser and choose **Download**.
- To continue later, start Binder again and upload your saved notebook with the upload button (the arrow pointing up) in the file browser.

## Python

The notebooks are in the [`Python`](Python) folder. 
The idea is that you watch the corresponding course videos first, then work through the notebook. 
We recommend that you try the exercises yourself before opening the solution.

| # | Notebook | Topic |
|---|----------|-------|
| 1 | [VariablesANDconditionals.ipynb](Python/VariablesANDconditionals.ipynb) | Variables, types, boolean logic, `if` statements |
| 2 | [Lists.ipynb](Python/Lists.ipynb) | Lists, loops, `append` |
| 3 | [functions.ipynb](Python/functions.ipynb) | Defining and using functions |
| 4 | [NumPy and MatPlotLib.ipynb](Python/NumPy%20and%20MatPlotLib.ipynb) | Arrays and plotting |
| 5 | [Reading files.ipynb](Python/Reading%20files.ipynb) | Reading and writing text files and tables |

Data files used by the notebooks (keep them in the same folder as the notebooks):

- `example.txt`: small text file for the first reading examples
- `catalog.csv`: astronomical catalogue used in the *Reading files* notebook
- `solution.out`: what your output file from the *Reading files* exercise should look like

## Linux

The folder [`Linux/Exercise 1/MyDesktop`](Linux/Exercise%201/MyDesktop) holds the files for the first command-line exercise.

To get a terminal in Binder: **File → New → Terminal**. Then go to the folder with the cd command.


## Running on your own computer

If you have Python installed and would rather work locally:

```bash
git clone https://github.com/haakoan/digitaltoolboxcourse.git
cd digitaltoolboxcourse
pip install -r requirements.txt
jupyter notebook
```
