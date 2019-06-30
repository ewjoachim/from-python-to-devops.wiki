## Theory

- 7 OSI layers, short introduction: https://www.techopedia.com/2/27094/networks/an-introduction-to-the-osi-model
- In particular, TCP/IP: https://en.wikipedia.org/wiki/Internet_protocol_suite (and mention that UDP also exists)
- The application layer
- netcat (`nc`)

## Experiments

```console
# Computer 1:
$ nc -l 12345
# Computer 2
$ nc ip-of-computer-1 12345
# Chat. Play Battleship through an improvised protocol
```

- netcat to simulate a server:

```console
$ nc -l 12345
```
Head your browser to http://localhost:12345/youpi

- In another tab, use netcat to simulate a client:
```console
$ nc -l example.com 80
GET / HTTP/1.1
Host: example.com
```

- Now we have enough information to answer in our first tab:
```
HTTP/1.1 200 OK
Content-Type: text/plain
Content-Length: 11

Hello World
```

## Going further

- Try sending an email with netcat using SMTP: https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol#SMTP_transport_example