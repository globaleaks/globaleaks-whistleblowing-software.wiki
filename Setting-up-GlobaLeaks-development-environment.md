This guide will help you set up an environment for working with the Globaleaks code base.

If you are an Ubuntu user you can skip this guide and use the official [setup_development_environment.sh](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/devel/scripts/setup_development_environment.sh) script.

These instructions are known to work on Ubuntu and Mac OSX. **Please note** that the commands that use `apt-get` are not available on non-debian based systems. You must find other ways to get the relevant software.

### Requirements
This guide assumes you run a debian based system.

We assume the following software is installed on your system:
* [Python](http://python.org/download/) version 2.7 already available on your system;

### Setup
Clone the repository:

###
````bash
 git clone https://github.com/globaleaks/GlobaLeaks.git
```

Install the latest versions of Pip, Virtualenv:

###
```bash
sudo apt-get update
sudo apt-get install build-essential python-pip libssl-dev libffi-dev python-virtualenv
```

Install the latest versions of NodeJS and NPM:

```bash
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Install the latest versions of Grunt and Bower:

```bash
sudo npm install -g grunt grunt-cli bower
```

Setup the client:

```bash
 cd GlobaLeaks/client
 npm install
 grunt setupDependencies
```

Setup the backend and its dependencies:

```bash
 cd GlobaLeaks/backend
 virtualenv -p python2.7 glenv
 source glenv/bin/activate
 python setup.py develop --always-unzip
```

### Running the GlobaLeaks backend in development mode

Usually the init script provided by the [GlobaLeaks
package](https://github.com/globaleaks/GlobaLeaks) relies on a system path like
`/var/globaleaks` to store instance files, and `/usr/share/globaleaks` to store
static file like the javascript+html client served by the backend service.

In the development environment, we can't rely on these path. Therefore you need to specify that the paths must change. The backend makes this easy with the following option "-z" (development mode):

```bash
./backend/bin/globaleaks -z -d -n
```

When running the globaleaks backend in a VM or an external server, to inform the backend of the server's ethernet IP address add the "-a" and "-i" options as follows – assuming the IP of the VM running globaleaks is 172.16.225.238:

```bash
./backend/bin/globaleaks -z -d -n -i 172.16.225.238 -a 172.16.225.238
```

When the backend starts, the service will expose these urls:

```
- http://127.0.0.1:8082
- http://localhost:8082
```

For more help with the available options run:

```
./backend/bin/globaleaks --help
```


**Other useful options**

    -l DEBUG, --loglevel DEBUG: enable verbose debug logging
    -n, --nodeamon: do not run in background, ^C kills the process
    -d, --disable-mail-torification: do not use Tor for email notifications

For even more control of the development settings, modify the `backend/globaleaks/settings.py` file.

### Unit testing
Globaleaks follows twisted's unit testing workflow – [trial](http://twistedmatrix.com/documents/current/core/howto/trial.html) – which should be already present on your environment after installing twisted.

Check that everything is ok by running the unit tests:
```
  cd backend/
  python setup.py test
```

If you run into an error, please reporting it to https://github.com/globaleaks/globaleaks/issues or try to resolve it yourself!

### Fin
Congratulations! You are now ready to contribute to the Globaleaks project or to customize your own Globaleaks Client installation.

If you've some issue, please check the [Troubleshooting Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Troubleshooting-guide)