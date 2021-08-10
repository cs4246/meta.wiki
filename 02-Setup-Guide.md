# Docker

## Installation

Since we will use Docker for our setup, you will need to install it first. Please follow the installation procedure based on your operating system given below.

### Linux (Ubuntu)

https://docs.docker.com/v17.12/install/linux/docker-ce/ubuntu/

### Mac

https://docs.docker.com/docker-for-mac/install/

### Windows

https://docs.docker.com/docker-for-windows/install/

## Base Image

Please follow the Docker usage guide: https://github.com/cs4246/docker-base. This is the preferred way to do things as to minimize the issues regarding compatibilities and complexities that might arise due to different hardware and operating system. 

However, if you like to live on the edge, you may not use this approach and follow the alternatives given below.

# Manual Setup
## Virtual Environment
Install the ``pyenv``, Python version management tools by executing
```
curl https://pyenv.run | bash
```  
After it's installed, you can start installing the appropriate version of Python (we use Python 3.7.4). If you are using Ubuntu or CentOS / RHEL, please install the required dependencies first [by following this guide](https://github.com/lablup/backend.ai/wiki/Install-Python-via-pyenv). Install the Python this way
```
pyenv install 3.7.4
```
Then, create the virtual environment
```
pyenv virtualenv 3.7.4 <name>
```
For example, if you want to name your environment cs4246 then execute the following command:
```
pyenv virtualenv 3.7.4 cs4246
```
Activate the cs4246 virtual environment
```
pyenv activate cs4246
```
Now you are ready to use the virtual environment. Remember, whenever you want to work with your virtual environment, re-execute the above command.

## Gym Grid Driving

Grid Driving environment, an OpenAI gym environment, will be used throughout the course. Please visit the simulator page to familiarize yourself: https://github.com/cs4246/gym-grid-driving.  

To install it in our virtual environment, first, you need to clone it into your desired directory
```
git clone https://github.com/cs4246/gym-grid-driving.git
```
Then move to the cloned directory, which by default would be ``gym-grid-driving``. If you are in Linux or Mac, then you can move directory by invoking 
```
cd gym-grid-driving
```
Then you can install the simulator
```
pip install -e .
```
For detail on how you can use the simulator, please visit the [Github page]([https://github.com/cs4246/gym-grid-driving](https://github.com/cs4246/gym-grid-driving)).