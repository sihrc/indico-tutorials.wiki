### About this Tutorial
This tutorial assumes readers have no programming experience and do not have a development environment. It will guide readers through setting up a development environment and producing the code to access advanced machine learning solutions.

If you run into any issues while following this tutorial: please feel free to create an issue on this repository or contact us at [contact@indico.io]()

##### Code Editor
You will probably need some kind of text editor for your code. Unless you have a preference already, I recommend [Atom](https://atom.io/).
### Table of Contents
###### Getting Started: Development Environment
[Ubuntu/linux]()<br>
[OSX]()<br>
[Windows]()
###### Using Indico
[Code]()

### Getting Started: Development Environment
###### Ubuntu / Linux
0. Open the Terminal application (CTRL + ALT + T) or (Super Key & search "Terminal") and update your package manager package lists.
```bash
sudo apt-get update
```
1. Install Python 2.7
```bash
sudo apt-get install -y python
```
2. Install `pip`, a python package manager
```bash
sudo apt-get install -y python-pip
```
3. Install the python developer library
```bash
sudo apt-get install -y build-essential python-dev
```
4. Install the imaging dependencies<br>
For Ubuntu 12.04 LTS or Raspian Wheezy 7.0
```bash
sudo apt-get install -y libtiff4-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.5-dev tk8.5-dev python-tk
```
For Ubuntu 14.04
```bash
sudo apt-get install -y libtiff5-dev libjpeg8-dev zlib1g-dev libfreetype6-dev liblcms2-dev libwebp-dev tcl8.6-dev tk8.6-dev python-tk
```
5. Install the indicoio Python package
```bash
sudo pip install indicoio
```

`indicoio` should be successfully installed, and you are now ready for the next step.

###### OSX
1. Open up a [Terminal](http://www.macworld.co.uk/feature/mac-software/get-more-out-of-os-x-terminal-3608274/) - Spotlight (CMD + SPACE) -> "Terminal"
2. Make sure you have XCode and its developers tools installed
```bash
xcode-select --install
```
3. Install [Homebrew](http://brew.sh/) (great package manager for OSX)
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Add Homebrew's path to the start of your existing $PATH variable
```bash
open ~/.profile
```
And add the following to the bottom of the file:
```bash
export PATH=/usr/local/bin:/usr/local/sbin:$PATH
```
Now, reload the profile.
```bash
source ~/.profile
```
4. Make sure you have Python2.7 installed
```bash
python --version
# should respond with Python 2.7.x
```
If you don't have python installed:
```bash
brew update
brew doctor
brew install python
```
5. Install the appropriate imaging libraries
```bash
brew install libjpeg
brew install zlib
```
6. Install the indicoio package for python
```bash
pip install indicoio
```

###### Windows
Setting up windows is going to be a little bit involved, so if you have a choice, I highly recommend using either OSX or Linux instead.

For development in Windows, I recommend getting [Cygwin](https://cygwin.com/install.html), which gives Windows some commands commonly found in Linux / OSX environments.

1. Download Cygwin and run the downloaded installer (64 bit or 32 bit [depending](http://windows.microsoft.com/en-us/windows/32-bit-and-64-bit-windows#1TC=windows-7)) Go ahead and choose all the default options. When it asks to choose a mirror, choose whichever one you'd like - it doesn't matter.

2. Add the cygwin path to your environment variables. [Instructions](https://www.microsoft.com/resources/documentation/windows/xp/all/proddocs/en-us/sysdm_advancd_environmnt_addchange_variable.mspx?mfr=true). For windows 8,10, you can access environment variables by searching "Environment Variables" in your start menu. <br><br>
Find the PATH variable under your System Environment Variables. Make sure there is a semicolon at the end ";" or add one if there isn't. Then, paste `C:\cygwin64\bin` at the end (ensure that folder exists). LEAVE THIS WINDOW OPEN. We'll be making more changes.

3.  Download the latest version of Python 2 (first link) [here](https://www.python.org/downloads/windows/). Choose the Windows x86(-64) MSI installer (again 64 bit or regular).

4. After you've run the Python Installer, go add to the PATH variable again: `C:\Python27` AND `C:\Python27\Scripts\`

5. Now, open a Command Prompt. (Start Menu + "cmd"). If you are on an older version of windows, you may have to do Start -> Run -> "cmd"

6. Test the commands to make sure everything was installed and setup properly
```bash
ls
python
pip
```
If `ls` fails, Cygwin was not installed and setup properly. <br>
If `python` fails, Python was not installed and setup properly. <br>
If `pip` fails, `C:\Python27\Scripts\` either does not exist or was not added properly. <br>

7. In the Command Prompt still:
```bash
pip install indicoio
```

#### Using Indico
Pull up your favorite code editor (Atom is the one recommended at the top of this tutorial).

1. Create a new file and save it as `testing-indico.py`
2. Add the following line to the top of this file:
```python
import indicoio
```
This imports the `indicoio` package which contains several functions that will help you access the Machine Learning APIs that [indico](https://indico.io/docs) provides.

3. Get your indico API key by signing up for [indico](https://indico.io/pay-per-call). You get a good number of free calls per month for your testing pleasures. You'll find it in your dashboard at the top once you log in.
4. Add it to the script!
```python
indicoio.config.api_key = "Paste your API Key here with the quotes"
```
Now you're ready to see some Machine Learning Action!

5. There are a bunch of APIs available. See the docs [here](https://indico.io/docs). Switch the code snippets to `python`. <br>
I urge you to check out all the different kinds of APIs indico provides and learn more about what they do [here](https://indico.io/product).

#### Sentiment HQ Example
```python
import indicoio
indicoio.config.api_key="your api key here"
print indicoio.sentiment_hq("Meditating on happiness makes me very happy.") # 0.994322896004
```

With an url to an article!
```python
import indicoio
indicoio.config.api_key="your api key here"
print indicoio.sentiment_hq("http://www.vanityfair.com/news/2015/10/the-serious-problem-with-treating-donald-trump-seriously", url=True) #ouch
# Let's get some keywords too! (this is a comment by the way. which are not run as code, but just comments)
print indicoio.keywords("http://www.vanityfair.com/news/2015/10/the-serious-problem-with-treating-donald-trump-seriously", url=True) #ouch
```
