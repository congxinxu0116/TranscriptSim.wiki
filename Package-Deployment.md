# Current Package Status: 
- URL: https://pypi.org/project/TranscriptSim/0.0.4/
- Version: 0.0.4

# Step by Step Deployment:
- Clone this repo on your local machine
- Create a folder called `dist` on your local machine like this:
```
.
├── dist  <-----------------
├── build                   # Files automatically generated while building the package. 
|   └── lib
│       └── TranscriptSim   
├── src                     # Source files 
|   └── TranscriptSim         # Main Location to store all .py files
├── test                    # Unit tests files
├── .gitignore              # GitHub Note on ignored files
├── pyproject.toml          # Minimal Configuration File
├── setup.cfg               # Package Set Up Information
├── LICENSE
└── README.md
```
- Closely Follow this tutorial: https://packaging.python.org/tutorials/packaging-projects/

# Frequently Asked Questions:

## When deploying the package to Test PyPi, I cannot copy and paste my API token to the password field. What should I do? 
- Read this post here: https://github.com/pypa/twine/issues/671#issuecomment-674510081
  - I was able to use the method suggested above to get it working on my Windows machine. 

## How to re-deploy the updated repository to Test PyPi or PyPi? I am getting an error about `File Already Exists`.
- Remove all files in the `\dist` folder
- Update the version number in `setup.py`
- (Optional) Update the installation instruction in README.md if the installation is written based on a specific version.
- Commit you updates to GitHub 
- Deploy from command line using this line
```
python -m twine upload --repository testpypi dist/*
```
- Enter username and password
  - Useranme: `__token__`
  - Password: Your API Token
- Check the URL provided within command line to see if the new version is successfully deployed.