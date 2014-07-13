##Node.js で Hello World を動かす

http://nodejs.org/ に書いてあるとおり

※「netfilter によって80番がブロックされていないこと」を確認しておく

```
# vi example.js
var http = require('http');
http.createServer(function (req, res) {
	res.writeHead(200, {'Content-Type': 'text/plain'});
	res.end('Hello World\n');
	}).listen(80, '0.0.0.0');
console.log('Server running at http://0.0.0.0:80/');

# node example
```
