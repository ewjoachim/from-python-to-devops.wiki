## Theory

The web as experienced by a browser (excluding API calls from within Javascript) is a subset of the HTTP experience:

- Only GET is used for 99% (personnal estimate) of pages, `POST` when you validate a form. Other verbs do not exist.
- When you load a page, its contents are expected to be HTML. This HTML page can link to resources, expected to be CSS, JS, images. CSS itself cas link to fonts. Except when downloading a file and using an API, these are the types a browser interacts with.
- Browser only has hardcoded specific reaction to very few status codes (401, 30X)
- Browser interacts with cookies, and cache
- The browser inspector allows you to have a lot of information on what the browser sends and recieve

## Experiments

Visit different website, identify what happens using the inspector

Using a python script (speaking to the socket directly), have fun (implement basic auth ? or cookies ? or... whatever)

```python
import socketserver


class HTTPRequestHandler(socketserver.StreamRequestHandler):
    def handle(self):
        # self.request is the TCP socket connected to the client
        method, path, protocol = self.rfile.readline().strip().split()
        headers = {}

        for line in iter(self.rfile.readline, b"\r\n"):
            line = line.strip()
            if not line:
                break
            name, value = line.split(b": ", 1)
            headers[name] = value

        body = None
        if b"Content-Length" in headers:
            body = self.rfile(int(headers[b"Content-Length"]))
        print(method, path, headers, body)
        # just send back the same data, but upper-cased
        self.request.sendall(
            b"""HTTP/1.1 200 Ok
Content-Type: text/plain
Content-Length: 11

Hello World"""
        )


if __name__ == "__main__":
    HOST, PORT = "localhost", 9999

    with socketserver.TCPServer((HOST, PORT), HTTPRequestHandler) as server:
        server.serve_forever()
```