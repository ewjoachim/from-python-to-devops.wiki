What is nginx
What can we do with nginx
Why is it useful to have nginx alongside gunicorn/uwsgi:
- HTTPS
- Buffering requests
- Load balancing
- Serving static files
- Service static files with authentication

https://www.devdungeon.com/content/nginx-tutorial

How do nginx can discuss with gunicorn/uwsgi:
- proxy pass, upstream
- Unix socket
- http://docs.gunicorn.org/en/stable/deploy.html

Exercise: given a empty debian docker, install and configure nginx to do the following:
- Proxy to a Python app with appropriate headers (check it !)
- Serve static files
- Serve a specific 500 page that is json
- Serve a static file after python auth (just `?auth=true`)

