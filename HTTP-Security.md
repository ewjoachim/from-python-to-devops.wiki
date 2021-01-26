## HTTPS

https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/

## OWASP Top 10

https://www.owasp.org/index.php/Top_10-2017_Top_10
(https://xkcd.com/327/)

## Security headers

(https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers#Security)

- Content-Security-Policy
- X-XSS-Protection
- Strict-Transport-Security (HSTS)
- X-Frame-Options
- Feature-Policy
- Referrer-Policy

## CORS

https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS

## CSRF

## XSS

- (self)
- Reflected
- Stored

And also

- Dom

# Experiment

From the user point of view, make this page `alert("xss")` with the 3 types of XSS.
Provide suggestions for fixing them too.

```python
from flask import Flask, make_response, request


app = Flask(__name__)

comments = [""]

@app.route("/", methods=['GET', 'POST'])
def hello():
    comment = request.form.get('comment')
    if comment:
        comments.append(comment)

    response = make_response(
        f"""<!DOCTYPE html>
<html><head><title>Flask XSS</title><meta charset="utf-8" /></head>
<body>
<h3>Hello (reflected)</h3>
<form>
    <p>Hello {request.args.get('name') or "Anonymous"}</p>
    <input name="name" placeholder="type something">
    <input type="submit">
    <p>Latest comment: { comments[-1] }</p>
</form>
<h3>Comments sections (stored)</h3>
<form method="post">
    <input name="comment" placeholder="type something">
    <input type="submit">
</form>
<h3>Echo<h3>
<form>
    <textarea id="input" placeholder="type something"></textarea>
    <p id="output"></p>
</form>
<script src="https://code.jquery.com/jquery-3.4.1.min.js"
    integrity="sha256-CSXorXvZcTkaix6Yvo6HppcZGetbYMGWSFlBw8HfCJo=" crossorigin="anonymous"></script>
<script>
    function handle() {{
        $("#output").html($(this).val());
    }}
    $(function () {{
        $("#input").keyup(handle);
        $("#input").keyup();
    }});</script>
</body></html>"""
    )

    response.headers["Content-Type"] = "text/html"
    return response

if __name__ == '__main__':
    app.run(debug=True)
```