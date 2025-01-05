A development environment is needed for two things:

1) Working on the code, obviously
2) Visually debugging why it is not working for you

## Requirements

- You must have Python 3 installed on your system.

## Step 1 - Clone the repo

First things first, `git clone ...` the project files in this repo.

## Step 2 - Local server

- Open a fresh terminal
- `cd` into the `server` folder in the project files
- Run `python3 -m venv env` to create a virtual environment
- Activate the virtual environment with `source venv/bin/activate` on Linux/Mac or `venv\Scripts\activate` on windows.
- Run `pip install -r requirements.txt` to install the server's dependencies

You can run the server with `python server.py`

It should say the server was started, and the process will run in that terminal until it crashes, or you press CTRL + C, or you close the terminal, or force quit the process some other way.

## Step 3 - Local client

- Open a fresh terminal
- `cd` into the `client` folder in the project files
- Run `python3 -m venv env` to create a virtual environment
- Activate the virtual environment with `source venv/bin/activate` on Linux/Mac or `venv\Scripts\activate` on windows.
- Run `pip install -r requirements.txt` to install the client's dependencies

You can run the client with `python client.py`

When you run the client it will be like any other installation. It will attempt to connect to the server and take you through the configuration process.

