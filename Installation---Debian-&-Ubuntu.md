	Keep in mind: This software is highly experimental.

Go to a directory of your choice and download the package.
Let's assume that you're going to install the bot to `/opt/ts3soundboard`.

	cd /opt
    wget <theurlyougotfromtheauthor>
    tar -xjf <thefileyoujustdownloaded>
    cd /opt/ts3soundboard

Now you need to download the TeamSpeak 3 Client and **install it**.

	wget http://dl.4players.de/ts/releases/3.0.16/TeamSpeak3-Client-linux_amd64-3.0.16.run
    chmod 0755 TeamSpeak3-Client-linux_amd64-3.0.16.run
    ./TeamSpeak3-Client-linux_amd64-3.0.16.run
    
You will need to accept the terms.

Now you need to configure the ini-File of the bot to match your directories.

	nano config.ini
    
Make sure that the TS3Path is correct:

	TS3Path = "/opt/ts3soundboard/TeamSpeak3-Client-linux_amd64/ts3client_linux_amd64"
    
Close the editor (Ctrl+O, Enter, Ctrl+X).

Now install several dependencies:

	sudo apt-get install libev4 x11vnc xinit xvfb libxcursor1

On debian you might as well have to install

	apt-get install libglib2.0-0

And finally copy the plugin to the plugins-directory of the TeamSpeak-Installation

	cp libsoundbot_plugin.so /opt/ts3soundboard/TeamSpeak3-Client-linux_amd64/plugins
    
Just to make sure

	chmod 0755 ts3bot

## Update

Make sure you're using the latest version:

	cd /opt/ts3soundboard
    ./ts3bot -update

## Usage

Start the bot

	cd /opt/ts3soundboard
	xinit /opt/ts3soundboard/ts3bot -- /usr/bin/Xvfb :1 -screen 0 800x600x16 -ac

(You might have to add your locale like `LC_ALL="en_US.UTF-8"` in front of that command if the TS-Client doesn't start up later on.)

> The bot will launch the TS3Client once and shut it down immediately. This is normal behavior, as this creates an initial configuration for the client. If you want to actually launch the bot, you'll have to do that from within the frontend.

Login at http://yourip:8087/ with default user **admin** and password **foobar**.

## Solving Problems / Bug reporting

Edit the config.ini-file and add

	LogLevel=10
    
That should give more verbose output when running the bot. If you cannot fix the issue by yourself, make sure to include the log with LogLevel set to 10 to the report / ticket. Thanks :)