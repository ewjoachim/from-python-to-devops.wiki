## Theory

The web as experienced by a browser (excluding API calls from within Javascript) is a subset of the HTTP experience:

- From a really basic standpoint, a browser is a program that does the following:
  - When a page is accessed through the address bar or a link, make a GET request to the corresponding URL, expecting HTML
  - Download the HTML, parse it, download associated resources (CSS, JS, fonts, images, ...)
  - Display the HTML with the CSS style. Execute the Javascript that can run logic, trigger page modifications and do HTTP calls to APIs
  - If a form is submitted, make a POST request, sending all the values of the `<input>` elements along
  - If a 301 or 302 is received, make a GET request to the url pointed by the "Location" header
  - If a 401 is received, ask the user for credentials, then redo the request with ["Basic auth"](https://fr.wikipedia.org/wiki/Authentification_HTTP#M%C3%A9thode_%C2%AB_Basic_%C2%BB)

Consequences:
- Only GET is used for 99% (personnal estimate) of pages, `POST` when you validate a form. Other verbs do not exist.
- When you load a page, its contents are expected to be HTML. This HTML page can link to resources, expected to be CSS, JS, images. CSS itself can link to fonts. Except when downloading a file and using an API, these are (more or less) the only types a browser frequently interacts with.
- Browser only has hardcoded specific reaction to very few status codes (401, 301, 302)
- Browser interacts with cookies, and cache and a lot of different headers

The browser inspector allows you to have a lot of information on what the browser sends and receives, especially, see the network tab.

## Experiments

Visit different website, identify what happens using the inspector

Using a python script (speaking to the socket directly), have fun (implement basic auth ? or cookies ? or... whatever)

```python
import dataclasses
import socketserver
from http import HTTPStatus
from typing import Dict, Optional
import logging

def serve(request: "Request") -> "Response":
    return Response(
        status=HTTPStatus.OK,
        headers={"Content-Type": "text/html", "Set-Cookie": f"name={d['name']}"},
        body=body.encode("utf-8"),
    )


@dataclasses.dataclass
class Request:
    method: str
    path: str
    headers: Dict[str, str]
    body: Optional[bytes]

    def __str__(self):
        return f"{self.method} {self.path}\nheaders: {self.headers}\nbody: {self.body}"


@dataclasses.dataclass
class Response:
    status: HTTPStatus
    headers: Dict[str, str]
    body: bytes

    def compute_content_length(self):
        self.headers["Content-Length"] = str(len(self.body))

    @property
    def status_line(self):
        return f"{int(self.status)} {self.status.phrase}"

    def __str__(self):
        return f"{self.status_line}\nheaders: {self.headers}\nbody: {self.body}"


class HTTPRequestHandler(socketserver.StreamRequestHandler):
    def handle(self):
        # self.request is the TCP socket connected to the client
        method, path, protocol = self.rfile.readline().decode("utf-8").strip().split()
        headers = {}

        for line in iter(self.rfile.readline, b"\r\n"):
            line = line.strip().decode("utf-8")
            if not line:
                break
            name, value = line.split(": ", 1)
            headers[name] = value

        body: Optional[bytes] = None
        if "Content-Length" in headers:
            body = self.rfile.read(int(headers["Content-Length"]))

        request = Request(method=method, body=body, headers=headers, path=path)
        logging.info(request)
        response = serve(request)
        response.compute_content_length()
        logging.info(response)

        headers = (
            f"""HTTP/1.1 {response.status_line}"""
            + "\n".join(f"{key}: {value}" for key, value in response.headers.items())
        ).encode("utf-8")
        self.wfile.write((headers + b"\n\n" + response.body).replace(b"\n", b"\r\n"))


if __name__ == "__main__":
    host, port = "localhost", 8889  # random.randint(8000, 9000)
    logging.basicConfig(level="INFO")
    print(f"http://{host}:{port}")
    with socketserver.TCPServer((host, port), HTTPRequestHandler) as server:
        server.serve_forever()

```