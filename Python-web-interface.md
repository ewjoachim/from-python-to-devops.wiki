- CGI
That's old. Know that it exists and roughly how it works.

CGI server: `python -m http.server --cgi 8000`

CGI script at ./cgi-bin/test.py
```python
#!/usr/bin/env python

import os
from pprint import pprint


def main():
    print("Content-Type: text/html")  # HTML is following
    print()  # blank line, end of headers
    print("<!DOCTYPE html><html><head><title>CGI script output</title></head>")
    print("<body><h1>This is my first CGI script</h1>")
    print("<p>Hello, world!</p><pre>")
    pprint(dict(os.environ)
    print("</pre></body>")


if __name__ == "__main__":
    main()

```
Then visit: http://0.0.0.0:8000/cgi-bin/test.py

- WSGI
Still old but more used.
http://wsgi.tutorial.codepoint.net/application-interface

Exercice: write a simple web application as WSGI, and run it with gunicorn or uwsgi

- Gunicorn and uWSGI

- ASGI
https://asgi.readthedocs.io/en/latest/introduction.html

Exercise: write a simple web application as a ASGI callable, and run it with uvcorn ? https://www.uvicorn.org/