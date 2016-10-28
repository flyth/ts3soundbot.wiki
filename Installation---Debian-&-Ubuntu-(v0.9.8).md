	Keep in mind: This software is highly experimental.

**Version 0.9.8 is outdated! If you wish to install the newer version 0.9.9, please visit [this page] (https://github.com/flyth/ts3soundbot/wiki/Installation---Debian-&-Ubuntu).**

There is a [video here](https://www.youtube.com/watch?v=54hGDTuDygk) showing you how to do the steps below if you find following videos easier.

If you're speaking German, there's also a great step-by-step video tutorial by TS-Coach available [here](https://www.youtube.com/watch?v=hew9XPG6Vbc).

Let's start by installing several dependencies:

	$ sudo apt-get install x11vnc xinit xvfb libxcursor1 ca-certificates bzip2
	$ sudo update-ca-certificates

On Debian and some Ubuntu versions you might as well have to install, so at least try

	$ sudo apt-get install libglib2.0-0

Let's assume that you're going to install the bot to `/opt/ts3soundboard` and are using the user `bot` with the group `bot`. You should be running all commands as this user.

	$ sudo mkdir -p /opt/ts3soundboard
	$ cd /opt/ts3soundboard
	$ sudo wget https://frie.se/ts3bot/sinusbot-0.9.8.tar.bz2

If that command results in SSL-Errors, you can **alternatively** try

	$ sudo curl -O https://frie.se/ts3bot/sinusbot-0.9.8.tar.bz2

Next, extract the bot:

	$ sudo tar -xjf sinusbot-0.9.8.tar.bz2

Copy the configuration (if you haven't started the bot before)

	$ sudo cp config.ini.dist config.ini

If you're running the bot under another user than root (and that's highly recommended), you need to change the ownership of the bot directory to that user now.

	$ sudo chown -R bot:bot /opt/ts3soundboard

(If you're using another user/group than "bot", replace bot:bot with **yourusername:yourusergroup**)

Now you need to download the TeamSpeak 3 Client and **install it**.

	$ wget http://dl.4players.de/ts/releases/3.0.18.2/TeamSpeak3-Client-linux_amd64-3.0.18.2.run
	$ chmod 0755 TeamSpeak3-Client-linux_amd64-3.0.18.2.run
	$ ./TeamSpeak3-Client-linux_amd64-3.0.18.2.run
    
You will need to accept the terms.

Now you need to configure the ini-File of the bot to match your directories.

	$ nano config.ini
    
Make sure that the TS3Path is correct (if you followed this tutorial step by step, it should already match):

	TS3Path = "/opt/ts3soundboard/TeamSpeak3-Client-linux_amd64/ts3client_linux_amd64"
    
Close the editor (Ctrl+O, Enter, Ctrl+X).

And finally copy the plugin to the plugins-directory of the TeamSpeak-Installation

	$ cp plugin/libsoundbot_plugin.so /opt/ts3soundboard/TeamSpeak3-Client-linux_amd64/plugins
    
Just to make sure that the bot is executable, enter

	$ chmod 0755 ts3bot

## Update

Make sure you're using the latest version:

	$ cd /opt/ts3soundboard
	$ ./ts3bot -update

## Usage

Start the bot

	$ cd /opt/ts3soundboard
	$ xinit /opt/ts3soundboard/ts3bot -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac

> The bot will launch the TS3Client once and shut it down immediately. This is normal behavior, as this creates an initial configuration for the client. If you want to actually launch the bot, you'll have to do that from within the frontend.

If you absolutely need the bot to start as root, use the following command instead. This is however not recommended!

	$ xinit /opt/ts3soundboard/ts3bot -RunningAsRootIsEvilAndIKnowThat -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac

Now login at http://yourip:8087/ with default user **admin** and password **foobar**.

## Troubleshooting

If the bot doesn't connect and you only see a "INFO TSClient quit" every time you try to start the bot **via the webinterface**, you might need to set your locale info manually when starting up the bot. Try to start it with

	$ LC_ALL="en_US.UTF-8" xinit /opt/ts3soundboard/ts3bot -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac

Exchange **en_US.UTF-8** to whatever locale you're using.

If that still doesn't help, try to manually start a TS client instance and see if that reports something useful:

	$ xinit /opt/ts3soundboard/TeamSpeak3-Client-linux_amd64/ts3client_linux_amd64 -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac

## Starting in a `screen`

If you want the bot to not shutdown when you close the connection to your server, you might want to use the tool `screen` or an init-script for your distribution (those have not yet been written).

Run

	$ apt-get install screen

to install it and then **before** you start the bot, start

	$ screen

once (follow the instructions). You can then disconnect from your server and reconnect to the bot session with

	$ screen -r

There are plenty tutorials on screen out there.

#  Optional
You can create a Shell File with Nano or GEdit(Desktop).

You need screen for the Shell.

Now, create the Shell File in the Folder from Musicbot and write in the File:

`	$ screen -S TSMBot xinit /opt/ts3soundboard/ts3bot -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac`

Save the File and give the File the Permissions with:

	`$ chmod +x Filename.sh`

Run the file.

	`$ ./filename.sh`

The Bot is running.