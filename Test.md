Testing
```
`<VirtualHost *:80>`
     `RewriteEngine on`
     `RewriteOptions Inherit`

     `Alias /media/ /home/ubuntu/janeway/src/media/`
     `<Directory /home/ubuntu/janeway/src/media>`
        `Require all granted`
     `</Directory>`

     `Alias /static/ /home/ubuntu/janeway/src/collected-static/`
     `<Directory /home/ubuntu/janeway/src/collected-static>`
        `Require all granted`
     `</Directory>`

     `WSGIApplicationGroup %{GLOBAL}`
     `WSGIScriptAlias / /home/ubuntu/janeway/src/core/wsgi.py`
     `WSGIDaemonProcess janeway python-path=/home/ubuntu/.virtualenvs/janeway/lib/python3.5/site-packages`
     `# <Location/>`
     `WSGIProcessGroup janeway`
     `# </Location>`
     `<Directory /home/ubuntu/janeway/src/>`
        `<Files wsgi.py>`
                `Require all granted`
        `</Files>`
     `</Directory>`

     `# http://wiki.apache.org/httpd/InternalDummyConnection`
     `# disable logging of the "(internal dummy connection)" requests.`
     `# may be skewing traffic reported by logwatch.`
     `SetEnvIf Remote_Addr "127\.0\.0\.1" loopback`
     `ErrorLog ${APACHE_LOG_DIR}/janeway_error.log`

     `# Possible values include: debug, info, notice, warn, error, crit,`
     `# alert, emerg.`
     `LogLevel warn`
     `CustomLog ${APACHE_LOG_DIR}/janeway.log vhost_combined env=!loopback`
`</VirtualHost>`
```
