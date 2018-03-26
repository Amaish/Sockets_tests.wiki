Welcome to the Sockets_tests wiki!

# Introduction

Sockets are used nearly everywhere, but are one of the most severely misunderstood technologies around. This wiki covers INET sockets, however they account for at least 99% of the sockets in use. Only STREAM sockets will be covered hopefully this will offer a better behavior and performance of a STREAM socket than anything else. The mystery of sockets will be cleared up, as well as some hints on how to work with blocking and non-blocking sockets. The wiki will start with blocking sockets, they offer a better understanding of sockets.


Part of the trouble with understanding these things is that “socket” can mean a number of subtly different things, depending on context. So first, let’s make a distinction between a “client” socket - an endpoint of a conversation, and a “server” socket, which is more like a switchboard operator. The client application (your browser, for example) uses “client” sockets exclusively; the web server it’s talking to uses both “server” sockets and “client” sockets.



## Creating a Socket

When you click on any browser link the browser does something like the following this:

      `#create an INET, STREAMing socket`
      `s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
      `#now connect to the web server on port 80`
      `# - the normal http port`
      `s.connect(("www.github.com", 80))`

When the `connect` completes, the socket s can be used to send in a request for the text of the page. The same socket will read the reply, and then be destroyed. That’s right, destroyed. Client sockets are normally only used for one exchange (or a small set of sequential exchanges).

In the web server it is a bit more complex. First, the web server creates a “server socket”:

      `#create an INET, STREAMing socket`
      `serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
      `#bind the socket to a public host, and a well-known port`
      `serversocket.bind((socket.gethostname(), 80))`
      `#become a server socket`
      `serversocket.listen(5)`

