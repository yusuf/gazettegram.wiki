Welcome to the gazettegram wiki!

# Getting Started
## Requirements
* Linux Server, sudo privilege, git
* Telegram Bot
* Chat-ID (Channel, User, etc)
* Python 3 / Sqlite 3
* Python : request, bs4

## Installation
### Python 3 (ubuntu server)
`sudo apt-get update`

`sudo apt-get install python3-pip python3-dev git`

`python3 --version`

`git clone https://github.com/kudanai/gazettegram.git`

`cd gazettegram`

`pip3 install bs4`

`pip3 install requests`

## Config
* create a bot
* create a channel
* make bot the admin of the channel and say hi to got via channel
* get the chat-id of the channel via api call details /getUpdates
* update the config-file

## Test

`python3 tg_jobs.py`

## Schedule
Use cron job

# References
* https://core.telegram.org/bots/api