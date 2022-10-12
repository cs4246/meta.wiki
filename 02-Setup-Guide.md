<!--There are two ways you can set up the programming environment:

- Use a Docker image that we have set up for you, which is **highly recommended**.
- Manually set it up by your self.
-->

# Docker (Recommended)

## Installation

Since we will use Docker for our setup, you will need to install it first. Please follow the installation procedure based on your operating system given below.

### Linux (Ubuntu)

<https://docs.docker.com/engine/install/ubuntu/>

### Mac

<https://docs.docker.com/docker-for-mac/install/>

### Windows

<https://docs.docker.com/docker-for-windows/install/>

**For Win10 home users**: if you meet some problems showing you cannot install docker desktop on win10 home, please try to update your os to latest version!

## Base Image

Please follow the Docker usage guide: <https://github.com/cs4246/docker-base>. This is the preferred way to do things as to minimize the issues regarding compatibilities and complexities that might arise due to different hardware and operating system. 

## Get Familer with Grid Driving Environment

Now you should have set up your docker and could run your codes in it. The environment we are going to work on is *Gym Grid Driving*, an OpenAI gym environment. Note that you **don't** have to install the Grid Driving environment anymore, as it has been included in the docker, but you may want to get familer with it, because we will carry out all the programming homeworks on it. For more details about how to use the simulator, please refer to:

1. The GitHub repo: <https://github.com/cs4246/gym-grid-driving>
2. A walk-through we prepared on Google Colab: <https://colab.research.google.com/drive/1nfE3Gdj6qkog43mihNkC-YFqT4jCgKRd>



<!-- 

# Manual Setup (Not Recommended)

However, if you like to live on the edge, you may not use this approach and follow the alternatives given below.

## Virtual Environment

We recommend using a python virtual environment to manage the packages, you can choose to use [Anaconda](https://www.anaconda.com/), [venv](https://docs.python.org/3/tutorial/venv.html), or any other package manager. Here we show you one of the methods using `pyenv` to manage the virtual environments.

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

Grid Driving environment, an OpenAI gym environment, will be used throughout the course. Please visit the simulator page to familiarize yourself: <https://github.com/cs4246/gym-grid-driving>.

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

For detail on how you can use the simulator, please visit a [walk-through](https://colab.research.google.com/drive/1nfE3Gdj6qkog43mihNkC-YFqT4jCgKRd) we prepared on Google Colab.

-->