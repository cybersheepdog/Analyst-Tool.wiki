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

# Configuration
## Setup & Configuration
- Sign up for the free API's of any of the modules you wish to use (If using this for business you should use your company's corporate API keys)
     - Current Modules Available:
          - Abuse IP DB - Requires an API Key
          - AlienVault OTX - Requires and API Key
          - VirusTotal - Requires an API Key
          - OpenCTI - Requires an API Key
     - **NOTE:**  It is recommended to at least configure the VirusTotal module.
- Open the config.ini file and place your API Keys in the appropriate place
```
[ABUSE_IP_DB]
accept = application/json
key = API_KEY_GOES_HERE

[VIRUS_TOTAL]
accept = application/json
x-apikey = API_KEY_GOES_HERE
user = VIRUS_TOTAL_PROFILE_USER_NAME_GOES_HERE

[ALIEN_VAULT_OTX]
otx_api_key = API_KEY_GOES_HERE
server = https://otx.alienvault.com/

[OTX_INTEL]
intel_list = COMA,SEPERATED,LIST,OF,OTX,PULSE,AUTHORS,GOES,HERE

[OPEN_CTI]
opencti_api_url = URL_FOR_OPENCTI_GOES_HERE
opencti_api_token = API_TOKEN_FOR_OPENCTI_GOES_HERE

[C2LIVE]
c2_live_url = 
c2_live_index = c20

```

# Running

## Linux
From within the directory where you have the virtual environment and repository cloned. To run the tool in Linux without the need for Jupyter Notebook simply run:
```python analyst_tool.py```

Should you wish to run it via Jupyter Notebook simply run the following command instead:

```jupyter notebook```

## Windows
Run the Jupyter Notebook App from the Windows Start menu and then navigate to the directory you cloned the repository to.  Then

![Jupyter Notebook Start Directory](/graphics/start_directory.png)
- Left click on the file named "Analyst Tool.ipynb"
- You will then be presented with the following which is the actual jupyter notebook:
![Jupyter Notebook Start Directory](/graphics/run.png)
- To begin using the notebook you can run it in one of 2 ways:
- 1. Left click the Run button
- 2. Ensure the box with the code is highlighted in blue (done by left clicking once) and pressing "Shift + Enter"
- It is now running and you should see the following output
     - **Note:** This will only occur the first time you run the notebook each time.  As it runs on a continuous loop to monitor your clipboard until killed.
- It will output the following
     - **Note** Your output may be different if you do not have all of the modules below configured.
![Jupyter Notebook Start Directory](/graphics/1st_run.png)

