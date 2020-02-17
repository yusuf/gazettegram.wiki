Welcome to the gazettegram wiki!

# Getting Started
## Requirements
* Linux Server, sudo privilege, git
* Python 3
* Sqlite 3
* Telegram bot
## Installation
### Python 3 (ubuntu server)
`sudo apt-get update`

`sudo apt-get install python3-pip python3-dev git nginx`

`python3 --version`

`git clone https://github.com/kudanai/gazettegram.git`

`cd gazettegram`

`sudo pip3 install virtualenv`

`virtualenv env`

`source env/bin/activate`

`pip3 install flask`

`pip3 install python-telegram-bot`

`pip3 install requests`

### Allow port 5000

`python3 gazette.py`
## Config
# References
* https://core.telegram.org/bots/api