Misc
====

Setting up Redis
----------------

.. code:: bash

  $ curl -O http://download.redis.io/redis-stable.tar.gz
  $ tar xvzf redis-stable.tar.gz
  $ cd redis-stable
  $ make
  $ make test
  $ sudo cp redis-server /usr/local/bin/
  $ sudo cp redis-cli /usr/local/bin/

To daemonize redis on a mac
---------------------------

Create a plist file:

.. code:: bash

  $ sudo vim /Library/LaunchDaemons/io.redis.redis-server.plist

Copy the following contents:

.. code:: xml
    
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
    <key>Label</key>
    <string>io.redis.redis-server</string>
    <key>ProgramArguments</key>
    <array>
      <string>/usr/local/bin/redis-server</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
  </dict>
  </plist>

Running the server on Apache
----------------------------

Create a file called `run.wsgi` in the main directory with the following contents:

.. code:: python

  # Virtualenv activation
  from os.path import abspath, dirname, join
  activate_this = abspath(join(dirname(__file__), 'venv/bin/activate_this.py'))
  execfile(activate_this, dict(__file__=activate_this))

  # Since the application isn't on the path
  import sys
  sys.path.insert(0, abspath(join(dirname(__file__)))

  # App factory
  from app import make_app
  application = make_app()

Then add a virtualhost in your Apache virtual host configuration file (often found at `/etc/apache2/extra/httpd-vhosts.conf`) with the following configuration:

.. code::

  <VirtualHost \*:80>
    ServerName [server_name]
    WSGIDaemonProcess [process_name] user=[process_user] threads=5
    WSGIScriptAlias / [path_to_wsgi_file]
    <Directory [path_to_root_directory]>
        WSGIProcessGroup [process_name]
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
    ErrorLog "[path_to_error_log]"
    CustomLog "[path_to_access_log]" combined
  </VirtualHost>
  

Links
-----

- http://redis.io/topics/quickstart
- http://naleid.com/blog/2011/03/05/running-redis-as-a-user-daemon-on-osx-with-launchd/
- http://infinitemonkeycorps.net/docs/pph/
- https://google-developers.appspot.com/chart/interactive/docs/index
- http://codemirror.net/
- http://networkx.lanl.gov/index.html

