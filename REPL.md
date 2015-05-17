Look! It's a pretty-printed, colorized REPL!

![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/wiki-repl.png)

This feature comes largely courtesy of [Whidbey](https://github.com/greglook/whidbey/), which adds in nREPL middleware to support it.

Note that if you're connecting to a running nREPL server somewhere else, that server needs to have the Whidbey / Ultra middleware passed in as an nREPL server argument in order for you to get syntax-highlighted output on the client side. Stacktraces and exceptions will print in colorized form regardless. 