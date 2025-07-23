This wiki page will walk you through the steps required to install and set up the project on your local machine. 

## Cloning the project repository
With a open terminal, clone the projects repository by executing the following command:
```bash
git clone https://git.scc.kit.edu/praktikum-ise-sose-2023/marcoschneider
```

It should now proceed to download the project repository. Wait for the download to finish before proceeding with the next step.

## (optional) Create virtual environment
You can optionally choose to run the project in a virtual environment. It is strongly recommended to do this if you have multiple python projects that you would like to run on your device. In this short guide I will show you how to get a virtual python environment running with pythons `venv` module.

First create the virtual environment by navigating your terminal into the projects `root` folder.

**Windows**
```bash
python -m venv venv
```

**Linux**
```bash
python3 -m venv venv
```

Now a new folder has been created in the projects root directory that includes the necessary files for the virtual environment. The folder should be called `venv`. (Make sure it is named this way to have the folder ignored by the preconfigured .gitignore file). After the preparation for the environment is done, the environment need to be activated.

For this execute the following command in a terminal that is located in the projects root directory.

**Windows**

```bash
venv\Scripts\activate
```

**Linux**

```bash
source venv/bin/activate
```	

Your terminal should now show a `(venv)` next to the path. If that is the case the virtual environment has been activated. If you encounter a terminal permission error take a look at [this post](https://stackoverflow.com/questions/56199111/visual-studio-code-cmd-error-cannot-be-loaded-because-running-scripts-is-disabl) or use CMD instead of powershell.

## Installing the Requirements
This project uses a "requirements.txt" file which includes all dependencies required to run this project. 

Execute the following command in a terminal that is located in the projects root directory. It should now proceed to download and install all dependencies required to run the project.

#### Windows

```
py -m pip install -r requirements.txt
```

#### Linux

```
pip install -r requirements.txt
```
