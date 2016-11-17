This guide will help you set up an environment for working with the Globaleaks code base. After completing this guide you will be ready to contribute to the Globaleaks project or customize your own installation of Globaleaks to the max!

If you are an Ubuntu user you can skip this guide and use the official [setup_development_environment.sh](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/devel/scripts/setup_development_environment.sh) bash script.


### Requirements
This guide assumes you run a Debian based system.

We assume the following software is installed on your system:
* [Python](http://python.org/download/) version 2.7 available as `python` in your path;
* [apt-get](http://manpages.ubuntu.com/manpages/wily/man8/apt-get.8.html) see the note below 

These instructions can work on other systems such as Mac OSX. Just **note** that the commands that use `apt-get` will not be available. You must use other methods instead of `apt-get` and `curl` to install `npm`, `nodejs`, `pip`, and `virtualenv`.


### Setup
Clone the repository:

###
````bash
 git clone https://github.com/globaleaks/GlobaLeaks.git
```

Install the latest versions of Pip and Virtualenv:

###
```bash
sudo apt-get update
sudo apt-get install build-essential python-pip libssl-dev libffi-dev python-virtualenv python-dev
```

Install the latest versions of NodeJS and NPM:

```bash
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Install the latest versions of Grunt and Bower:

```bash
sudo npm install -g grunt-cli bower
```

Setup the client:

```bash
 cd GlobaLeaks/client
 npm install
 bower update
```

Setup the backend and its dependencies:

```bash
 cd GlobaLeaks/backend
 virtualenv -p python2.7 glenv
 source glenv/bin/activate
 pip install -r requirements.txt
```

### Run the Backend

Usually the init script provided by the [GlobaLeaks
package](https://github.com/globaleaks/GlobaLeaks) relies on a system path like
`/var/globaleaks` to store instance files, and `/usr/share/globaleaks` to store
static file like the javascript+html client served by the backend service.

In a development environment, we can't rely on these path. Therefore, we need to specify that the paths must change. The backend makes this easy with the following option "-z" (development mode):

Note that all of the following commands are executed from `GlobaLeaks/backend`.

```bash
./bin/globaleaks -z "Random GL Dev" -d -n
```

When running the globaleaks backend in a VM or an external server, to inform the backend of the server's ethernet IP address add the "-a" and "-i" options as follows – assuming the IP of the VM running globaleaks is 172.16.225.238:

```bash
./bin/globaleaks -z "blah@blah.org" -d -n -i 172.16.225.238 -a 172.16.225.238
```

When the backend starts, the service will expose these urls:

```
- http://127.0.0.1:8082
- http://localhost:8082
```

For more help with the available options run:

```bash
./bin/globaleaks --help
```

Some useful options for development are: 

```
    -l DEBUG, --loglevel DEBUG: enable verbose debug logging
    -n, --nodeamon: do not run in background, ^C kills the process
    -d, --disable-mail-torification: do not use Tor for email notifications
```

For even more control of the development settings, modify the `settings.py file in `backend/globaleaks/`

### Run Some Tests
Globaleaks follows twisted's unit testing workflow named [trial](http://twistedmatrix.com/documents/current/core/howto/trial.html) which should already be in your environment after installing twisted.

Ensure that the system is working properly by running the unit tests:
```bash
  trial globaleaks
```

Additionally test that the system works end to end using a browser test:
```bash
# Daemonize a fresh instance of globaleaks:
./bin/globaleaks -z "rando calrissian" -n -d
# Run the browser tests (they require firefox)
cd client
grunt protractor:coverage
```

If you would like to run the end2end protractor tests with chrome run the following command to get the lasted version of the chrome driver for your operating system:

```bash
./client/node_modules/protractor/bin/webdriver-manager update
```

Then you can run the chrome browser with:
```bash
grunt protractor:test
```


### Deal with the internationalization of GlobaLeaks
In order to push translations on Transifex the following grunt commends are available.

All the commands should be run from inside the `/client` directory.

#### Push translations source

```bash
grunt pushTranslationsSource
```

#### Pull updated translations
```bash
grunt updateTranslations
```

### Getting Help

If you run into an error at this step or any previous step, read the [Troubleshooting Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Troubleshooting-guide). If that doesn't help, please report the issue to the [ticketing system](https://github.com/globaleaks/globaleaks/issues) or try to resolve it yourself!

### Fin

Congratulations! You are done! If you found anything out of order, out of date, or inaccurate please create an issue!