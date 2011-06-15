The following are some notes from deploying webolith on an AWS instance.

Requirements:  
* Django 1.3 or greater (wget the source from the django project site and install it)  
* MySQL (yum install mysql). Create a user and a database named djAerolith and grant access to user for this database. grant all on djAerolith.* to aerolith@localhost;  
* yum install MySQLdb -- this is the Python MySQL interface  
* django-registration from https://bitbucket.org/ubernostrum/django-registration/  
* .db files for lexica created by my Aerolith desktop program (will translate these over to Python or make them easier to package in the near future). Use wordDbPopulator.py with these to populate Django databases.  

nginx, gunicorn:

http://ericholscher.com/blog/2010/aug/16/lessons-learned-dash-easy-django-deployment/

sudo easy_install -U gunicorn  

* Add 'gunicorn' to your installed apps  
* python manage.py run_gunicorn --config ../gunicornConf.py --daemon
* kill -HUP \`cat /home/ec2-user/webolith/gunicorn.pid\`  to reload new configuration/new code

sudo yum install nginx  

nginx start: sudo /etc/init.d/nginx start  
conf file is at /etc/nginx/nginx.conf

to restart:  
find pid of nginx master and send -HUP to it   
sudo kill -HUP \`cat /var/run/nginx.pid\`  

my nginx conf file:


    user              nginx;
    worker_processes  1;

    error_log  /var/log/nginx/error.log;
    #error_log  /var/log/nginx/error.log  notice;
    #error_log  /var/log/nginx/error.log  info;

    pid        /var/run/nginx.pid;


    #----------------------------------------------------------------------
    # Events Module 
    #
    #   http://wiki.nginx.org/NginxHttpEventsModule
    #
    #----------------------------------------------------------------------

    events {
        worker_connections  1024;
    }


    #----------------------------------------------------------------------
    # HTTP Core Module
    #
    #   http://wiki.nginx.org/NginxHttpCoreModule 
    #
    #----------------------------------------------------------------------

    http {
        include       /etc/nginx/mime.types;
        default_type  application/octet-stream;

        log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                          '$status $body_bytes_sent "$http_referer" '
                          '"$http_user_agent" "$http_x_forwarded_for"';

        access_log  /var/log/nginx/access.log  main;

        sendfile        on;
        #tcp_nopush     on;

        #keepalive_timeout  0;
        keepalive_timeout  65;

        #gzip  on;
        
        upstream app_server {
        	server 127.0.0.1:8000 fail_timeout=0;
        }
	

        server {
            listen       80;
            server_name  .aerolith.org;

            #charset koi8-r;

            #access_log  logs/host.access.log  main;
	
	    #root /home/ec2-user/webolith_static;

	     location /static/ {
	     # check for static file, if not found proxy to app
	       alias /home/ec2-user/webolith_static/;
    #	   try_files $uri @proxy_to_app;
	       
	     }

	     location / {
	        try_files $uri @proxy_to_app;
	     }

    #	 location /static/
    #	 {

    # }


	     location @proxy_to_app {
	     	  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		      proxy_set_header Host $http_host;
		      proxy_redirect off;
                      #proxy_buffering off; # turn off proxy buffering if using async workers
		      proxy_pass http://app_server;
		      }

        }

        # Load config files from the /etc/nginx/conf.d directory
        include /etc/nginx/conf.d/*.conf;

    }

also, install gevent in order to have gunicorn async workers (some of my requests take a bit of time, may want to limit this or handle it more gracefully - async may be the way)  
sudo yum install libevent  
sudo yum install libevent-devel  
sudo yum install python-devel  
sudo easy_install gevent  

***
For blog app, need a lot more dependencies. Just install this: https://github.com/nathanborror/django-basic-apps with setup.py install, USING THIS SETUP.PY SCRIPT, https://github.com/azuer88/django-basic-apps/blob/c757ee207b4e699ddf2c4cd00bb495d9a3b65ca9/setup.py  
Make sure to install every dependency listed here: https://github.com/nathanborror/django-basic-apps#readme

***
For django-assets, need to install this with setup.py install: https://github.com/miracle2k/webassets
and this: https://github.com/zacharyvoase/cssmin

***
easy-install recaptcha_client  