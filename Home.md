Welcome to the VizDoom-Keras-RL wiki!

## Setup Using Conda
1. Install conda from https://www.anaconda.com/download/#linux
2. Downgrade python3.6
    ```
    $ conda install python=3.6
    Solving environment: done
    ```
3. Install tensorflow & keras
    ```
    $ pip install tensorflow-gpu==1.7.0
    $ pip install keras==2.0.5
    ```
4. Install vizdoom
    ```
    $ sudo apt-get install libsdl2-dev
    $ pip install vizdoom
    Collecting vizdoom
      Using cached
    https://files.pythonhosted.org/.../vizdoom-1.1.6.tar.gz
    Requirement already satisfied: numpy in /home/rofox/anaconda3/lib/python3.6/site-packages (from vizdoom) (1.15.4)
    Building wheels for collected packages: vizdoom
      Running setup.py bdist_wheel for vizdoom ... done
      Stored in directory: /home/rofox/.cache/pip/wheels/93/f3/1c/f629cfe6a7817526bfaa29892c99d03bcbba1ff43aadeaa3f5
    Successfully built vizdoom
    Installing collected packages: vizdoom
    Successfully installed vizdoom-1.1.6
    ```