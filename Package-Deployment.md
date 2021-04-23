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
1. Update package version in `setup.cfg`. For example, change `0.0.6` to `0.0.7`.
2. Copy the code below to command line, update the file path and run. This removed all files in the `dist` folder
```
rm C:\path_to_repo\GitHub\TranscriptSim\dist\*
```
3. Rebuild the package by running this line
```
python -m build
```
4. Upload updated package to PyPi by runnig this line
```
twine upload dist/*
```
5. Enter username and password
  - Useranme: `__token__`
  - Password: Your API Token
- Check the URL provided within command line to see if the new version is successfully deployed.