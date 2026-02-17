# Monbot forks + alternatives scan

## Network check

Command: curl -I https://api.github.com
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (56) CONNECT tunnel failed, response 403
HTTP/1.1 403 Forbidden
content-length: 9
content-type: text/plain
date: Sun, 01 Feb 2026 23:37:04 GMT
server: envoy
connection: close


Command: python - <<'PY' (GitHub API fetch attempt)
Traceback (most recent call last):
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 1348, in do_open
    h.request(req.get_method(), req.selector, req.data, headers,
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 1283, in request
    self._send_request(method, url, body, headers, encode_chunked)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 1329, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 1278, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 1038, in _send_output
    self.send(msg)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 976, in send
    self.connect()
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 1448, in connect
    super().connect()
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 952, in connect
    self._tunnel()
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/http/client.py", line 925, in _tunnel
    raise OSError(f"Tunnel connection failed: {code} {message.strip()}")
OSError: Tunnel connection failed: 403 Forbidden

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<stdin>", line 8, in <module>
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 216, in urlopen
    return opener.open(url, data, timeout)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 519, in open
    response = self._open(req, data)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 536, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 496, in _call_chain
    result = func(*args)
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 1391, in https_open
    return self.do_open(http.client.HTTPSConnection, req,
  File "/root/.pyenv/versions/3.10.19/lib/python3.10/urllib/request.py", line 1351, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error Tunnel connection failed: 403 Forbidden>

## Next steps

Network access to api.github.com appears blocked in this environment. To fetch trending forks and alternatives, run the following locally:

- curl -s https://api.github.com/repos/osmanvarolus-art/monbot/forks?per_page=100 > forks.json
- python scripts to sort by stargazers_count and pushed_at
- curl -s 'https://api.github.com/search/repositories?q=chatgpt+word+add-in' > search.json
