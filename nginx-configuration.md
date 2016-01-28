
### nginx config for django

Having a single server config contain all of mcsimulator, mediawiki and moodle, and altering a copy of the default configuration is by far the easiest. Add this to your nginx configuration to enable mcsimulator:

<pre>
    root /srv/mcweb;
    index index.html index.htm index.php;

    server_name mcstas-02.fysik.dtu.dk;
    charset utf-8;

    client_max_body_size 75M;

    # simulator
    rewrite ^/simulator/(.*)$ /;
    location /static {
        alias      /srv/mcweb/McWeb/static;
    }
    location /out {
        alias      /srv/mcweb/McWeb/out;
    }
    location / {
        uwsgi_pass unix:/srv/mcweb/McWeb/mcweb.sock;
        include    /srv/mcweb/McWeb/nginx/uwsgi_params; #these also exist in /etc/nginx/
    }
</pre>

NOTE: The server name, "mcstas-02.fysik.dtu.dk", is just an example and you should fill in your own server name.

After altering any configurations, restart nginx:

    $ sudo service nginx restart
