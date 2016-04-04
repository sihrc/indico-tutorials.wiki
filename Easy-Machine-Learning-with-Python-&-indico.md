### About this tutorial
This tutorial assumes readers have no programming experience and do not have a development environment. It will guide readers through setting up a development environment and producing the code to access advanced machine learning solutions.

If you run into any issues while following this tutorial: please feel free to create an issue on this repository or contact us at contact@indico.io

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
1. Installing Python 2.7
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
4. Install the Imaging dependencies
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
```
export PATH=/usr/local/bin:/usr/local/sbin:$PATH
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
