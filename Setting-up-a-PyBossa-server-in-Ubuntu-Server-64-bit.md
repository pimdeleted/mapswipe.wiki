# Installing a PyBossa server in an Amazon EC2 virtual machine

N.B. This is just how I do it. Results may vary; all I can guarantee is that what I did resulted in a functioning server and that I’ve documented the process carefully and in detail.

These instructions are based on [the official Pybossa hand-install instructions](http://docs.pybossa.com/en/latest/install.html) with a few added steps that were necessary for it to work on my machine.

Get an amazon instance, get a an ssh keypair (.pem file), and log in using, for example:

    ssh -i "pybossa-keypair.pem" ubuntu@ec2-52-23-255-105.compute-1.amazonaws.com

## Install a virtual Ubuntu Server machine

first set up a VM with [Ubuntu 14.04 (trusty) Server 64-bit](http://www.ubuntu.com/download/server) in VirtualBox. When asked what utilities to include during install, tick only the ssh server. I used pybossa as both a hostname and username. 

Once installed, go into the VirtualBox settings for the machine and change the network type from the default NAT to Bridged Adapter. That simplifies accessing it via ssh on the local network; just type ```ifconfig``` into the machine, read the local IP address from the output of ifconfig.

Once the server is installed, ssh into it using ```ssh pybossa@ip.ad.dr.es```. The remainder of the instructions, unless otherwise noted, are entered via ssh on the guest virtual server, not on your host machine.

## Prep the machine with some infrastructure

Install git:

    sudo apt-get install git-core

Install PostgreSQL with the various python-related utilities you'll need:

    sudo apt-get install postgresql postgresql-server-dev-all libpq-dev python-psycopg2

Install VirtualEnv to keep the Python environment cleanly separated from the rest of the system:

    sudo apt-get install python-virtualenv

And a bunch of compilers and related utilities:

    sudo apt-get install python-dev build-essential libjpeg-dev libssl-dev swig libffi-dev

And the Redis data structure server:

    sudo apt-get install redis-server

## Now start the actual install.

get the PyBossa source code:

    git clone --recursive https://github.com/PyBossa/pybossa

Change directory into the source code folder and set up a VirtualEnv folder for the Python distribution you'll pack into the project:

    cd pybossa
    virtualenv env
Activate the virtual Python environment:
  
    source env/bin/activate

Install pip and use it to bring in the required libraries, which are already listed in the requirements.txt file:

    pip install -U pip
    pip install -r requirements.txt

Copy some settings from template files into actual settings files:

    cp settings_local.py.tmpl settings_local.py
    cp alembic.ini.template alembic.ini

Create and populate a configuration file for the Redis server in Sentinel mode:

    echo '
    sentinel monitor mymaster 127.0.0.1 6379 2
    sentinel down-after-milliseconds mymaster 60000
    sentinel failover-timeout mymaster 180000
    sentinel parallel-syncs mymaster 1
    ' > sentinel.conf

Fire up the Redis server in Sentinel mode:

    redis-server contrib/sentinel.conf --sentinel

Add a PostgreSQL user:

    sudo su postgres
    createuser -d -P pybossa

Use the password ```tester``` for the postgres userwhen prompted.

Then create a database "pybossa' with user 'pybossa', and exit the postgres user:

    createdb pybossa -O pybossa
    exit


## Now a horrible hack of a workaround for some bugs

The next few commands will fail with error messages relating to some constants that can't be properly imported for some reason.  I have no idea if those constants are needed for anything, but I removed the imports and didn't seem to suffer any ill effects.  

In env/local/lib/python2.7/site-packages/flask_misaka.py there is a section labelled 

    #import constants for compatibility

It's followed by a bunch of alias assignments. 

In that section, remove all of the aliases after TABLE_HEADER. Be careful of the closing bracket (presumably if removed it will bollix the script).

Then there is a list called ALIAS_EXT that has a bunch of items in it; nuke everything after EXT_TABLES".

## Ok, carry on.

Start up the task worker:

    nohup python app_context_rqworker.py scheduled_jobs super high medium low &

Then call the Pybossa utility that populates the database:

    python cli.py db_create

And fire up the server!

    nohup python run.py &

Now, on your _host_ machine, browse to the URL where the server should to be visible:

    http://localhost:5000
    http://ec2-52-23-255-105.compute-1.amazonaws.com:5000/

With any luck, now you've got a working Pybossa server that you can create an account on, and mess about with creating actual tasks.  However, this server isn't ready to handle an actual user load, for that you need to put it behind an Nginx server to handle real traffic.  That's here: [Deploying PyBossa with nginx and uwsgi](http://docs.pybossa.com/en/latest/nginx.html).


