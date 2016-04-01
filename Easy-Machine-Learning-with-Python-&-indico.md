### About this tutorial
This tutorial assumes readers have no programming experience and do not have a development environment. It will guide readers through setting up a development environment and producing the code to access advanced machine learning solutions.

If you run into any issues while following this tutorial: please feel free to create an issue on this repository or contact us at contact@indico.io

### Getting Started: Development Environment
[Ubuntu/linux]()
[OSX]()
[Windows]()

#### Ubuntu / Linux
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

#### OSX
0. Open up a Terminal - Spotlight (CMD + SPACE) -> "Terminal"
1.
brew install libjpeg zlib