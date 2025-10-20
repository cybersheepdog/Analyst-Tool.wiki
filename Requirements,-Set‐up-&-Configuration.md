# Setup

## Linux
For Linux I recommend using a virtual python environment.

```
virtualenv Analyst-Tool
mv Analyst-Tool test
git clone https://github.com/cybersheepdog/Analyst-Tool.git
cd test && mv * ../Analyst-Tool && cd .. && rm -f test && cd Analyst-Tool
source bin/activate
pip install -r requirements
```

The above will allow you to run it from the Linux CLI.  I you would also like to use the Jupyter Notebook you can also install the following in your activated python virtual environment.

```
pip install jupyter
```

## Windows
- Install [Anaconda](https://www.anaconda.com/products/individual)
- Install [Git-Bash](https://git-scm.com/downloads/win)
- Run git-bash and navigate to the directory you wish to run the Analyst Tool from
- ```git clone https://github.com/cybersheepdog/Analyst-Tool.git```
- Open Anaconda prompt and type:
     - ```conda update conda```
- Once the update finishes navigate to the directory where you cloned this repository
- In the Anaconda prompt type:
     - ```pip install -r requirements.txt```
- Once this completes simply run jupyter notebook
     - If not run from the directory you cloned this repository to then navigate there now.
          - It should look like the following:
![Jupyter Notebook Start Direcory](/graphics/start_directory.png)
- Left click on the file named "Analyst Tool.ipynb"
- You will then be presented with the following which is the actual jupyter notebook:
![Jupyter Notebook Start Direcory](/graphics/run.png)
- To begin using the notebook you can run it in one of 2 ways:
- 1. Left click the Run button
- 2. Ensure the box with the code is highlighted in blue (done by left clicking once) and pressing "Shift + Enter"
- It is now running and you should see the following output
     - **Note:** This will only occurr the first time you run the notebook each time.  As it runs on a continuous loop to monitor your clipboard until killed.
- It will output the following
     - **Note** Your output may be different if you do not have all of the modules below configured.
![Jupyter Notebook Start Direcory](/graphics/1st_run.png)