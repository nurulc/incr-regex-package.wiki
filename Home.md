# Incremental Regular Expression (RegExp)
## Problem Statement

I would like a tool to validate user input (in a text box), and traditionally you can use a custom function or  use a [Regular Expression](https://en.wikipedia.org/wiki/Regular_expression) to do just that. In the case of a custom validator you you can do just about any thing, but the simplest is to wait until the input focus is lost and check if the input is valid and similarly for a regular expression. 

But suppose we want the following

* Validate text entered in input box (at the end)
* If the input so far (partial input) is valid but not complete
* Let use type in only valid characters
* Give user hint on what he or she can type
* Auto complete if the user has no choice in what they can type next (smart auto-complete)

Nice to have:
* Support fixed field input such as date, credit card number, credit card expiry date ...
* Allow you to move the text cursor in the input box and do a good job of deleting and adding characters and try not to mess up the input while keeping the input valid (this is rather a complex requirement and hard to implement well). The trick here is to maintain the principle of least surprise for the user, i.e. what the computer does should make sense and not confuse the user.


A custom validator can certainly do all of the above but it would be hard to implement.

A regular expression matcher will not help with anything except the the very first bullet point, because the JavaScript __RegExp__ requires the entire input before it will validate. 

Although JavaScript's own RegExp will not help, but I will show you how a custom regular expression  (incr-regexp-package) library can help with all of the above points.

## Introduction
Now that I have explained the reason for this package the following are the 
main capabilities of _incr-regexp-package_:

* Custom implementation of regular expression matcher
* Supports almost all the capabilities of JavaScript RegExp language (no Positive and negative lookaheads)
* Supports matching one character at a time (to support matching as you type)
* Tells you if the matching is complete or requires more input
* Tells you the next character or set of characters (one of the folling) it expects
* Provides an input mask for the remaining characters (following the input)
* returns a list of hints for the  completion of the input


This package is not meant to replace Javascript's regular expression capability. Its purpose is to support some special cases that I have not found in any RegExp library. You can see the demo using the package to build a input validator.

[Demo here](https://nurulc.github.io/rxinput.html). _I guarantee, that the demo will send any data anywhere, will not mess up you browser, show any advertising or do any other obnoxious stuff. Everything runs within the browser and uses the github  server to download html and scripts. One note: If you use the regular expression visualizer, the demo uses a site [https://regexper.com/](https://nurulc.github.io/regexp-visualizer.html#Yes%7CNo%7CNada%7CYep)_

* Note: _The demo is a good way to try out your own regular expression and to learn about regular expression matching_ 

JavaScript has a very fast robust [Regular Expression](https://en.wikipedia.org/wiki/Regular_expression) capability. Indeed it is so useful and fast it is used in most string processing applications, parsers... Using regular expressions is usually much faster than iterative character by character processing. Secondly it is quite challenging to build a robust regular expression package. So what foolishness inspired me to build a regular expression parser in JavaScript and why would anybody want to use this. Firstly, this is not intended to be a replacement for JavaScript RegExp. The primary purpose of this package is to do input validation (as you type). 

## How it works

To explain how this regular expression matcher works we have to step back a bit and explain how most matchers work. I will do that with an example.

Suppose we have the following regular expression:

> /Yes|No|Nada|Yep/

The first thing RegExp does is to parse the expression and turn it into a finite state machine

![](data:image/svg+xml;base64,CiAgICAgICAgICAgIDxzdmcgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIiB4bWxu%0D%0AczpjYz0iaHR0cDovL2NyZWF0aXZlY29tbW9ucy5vcmcvbnMjIiB4bWxuczpyZGY9Imh0dHA6Ly93%0D%0Ad3cudzMub3JnLzE5OTkvMDIvMjItcmRmLXN5bnRheC1ucyMiIHZlcnNpb249IjEuMSIgd2lkdGg9%0D%0AIjEzOC42ODc1IiBoZWlnaHQ9IjEzMSI+CiAgICAgICAgICAgICAgPGRlZnM+CiAgICAgICAgICAg%0D%0AICAgICA8c3R5bGUgdHlwZT0idGV4dC9jc3MiPnN2ZyB7CiAgICAgICAgICAgIGJhY2tncm91bmQt%0D%0AY29sb3I6ICNmZmY7IH0KICAgICAgICAgIAogICAgICAgICAgLnJvb3QgdGV4dCwKICAgICAgICAg%0D%0AIC5yb290IHRzcGFuIHsKICAgICAgICAgICAgZm9udDogMTJweCBBcmlhbDsgfQogICAgICAgICAg%0D%0ACiAgICAgICAgICAucm9vdCBwYXRoIHsKICAgICAgICAgICAgZmlsbC1vcGFjaXR5OiAwOwogICAg%0D%0AICAgICAgICBzdHJva2Utd2lkdGg6IDJweDsKICAgICAgICAgICAgc3Ryb2tlOiAjMDAwOyB9CiAg%0D%0AICAgICAgICAKICAgICAgICAgIC5yb290IGNpcmNsZSB7CiAgICAgICAgICAgIGZpbGw6ICM2YjY2%0D%0ANTk7CiAgICAgICAgICAgIHN0cm9rZS13aWR0aDogMnB4OwogICAgICAgICAgICBzdHJva2U6ICMw%0D%0AMDA7IH0KICAgICAgICAgIAogICAgICAgICAgLmFuY2hvciB0ZXh0LCAuYW55LWNoYXJhY3RlciB0%0D%0AZXh0IHsKICAgICAgICAgICAgZmlsbDogI2ZmZjsgfQogICAgICAgICAgCiAgICAgICAgICAuYW5j%0D%0AaG9yIHJlY3QsIC5hbnktY2hhcmFjdGVyIHJlY3QgewogICAgICAgICAgICBmaWxsOiAjNmI2NjU5%0D%0AOyB9CiAgICAgICAgICAKICAgICAgICAgIC5lc2NhcGUgdGV4dCwgLmNoYXJzZXQtZXNjYXBlIHRl%0D%0AeHQsIC5saXRlcmFsIHRleHQgewogICAgICAgICAgICBmaWxsOiAjMDAwOyB9CiAgICAgICAgICAK%0D%0AICAgICAgICAgIC5lc2NhcGUgcmVjdCwgLmNoYXJzZXQtZXNjYXBlIHJlY3QgewogICAgICAgICAg%0D%0AICBmaWxsOiAjYmFkYTU1OyB9CiAgICAgICAgICAKICAgICAgICAgIC5saXRlcmFsIHJlY3Qgewog%0D%0AICAgICAgICAgICBmaWxsOiAjZGFlOWU1OyB9CiAgICAgICAgICAKICAgICAgICAgIC5jaGFyc2V0%0D%0AIC5jaGFyc2V0LWJveCB7CiAgICAgICAgICAgIGZpbGw6ICNjYmNiYmE7IH0KICAgICAgICAgIAog%0D%0AICAgICAgICAgLnN1YmV4cCAuc3ViZXhwLWxhYmVsIHRzcGFuLAogICAgICAgICAgLmNoYXJzZXQg%0D%0ALmNoYXJzZXQtbGFiZWwgdHNwYW4sCiAgICAgICAgICAubWF0Y2gtZnJhZ21lbnQgLnJlcGVhdC1s%0D%0AYWJlbCB0c3BhbiB7CiAgICAgICAgICAgIGZvbnQtc2l6ZTogMTBweDsgfQogICAgICAgICAgCiAg%0D%0AICAgICAgICAucmVwZWF0LWxhYmVsIHsKICAgICAgICAgICAgY3Vyc29yOiBoZWxwOyB9CiAgICAg%0D%0AICAgICAKICAgICAgICAgIC5zdWJleHAgLnN1YmV4cC1sYWJlbCB0c3BhbiwKICAgICAgICAgIC5j%0D%0AaGFyc2V0IC5jaGFyc2V0LWxhYmVsIHRzcGFuIHsKICAgICAgICAgICAgZG9taW5hbnQtYmFzZWxp%0D%0AbmU6IHRleHQtYWZ0ZXItZWRnZTsgfQogICAgICAgICAgCiAgICAgICAgICAuc3ViZXhwIC5zdWJl%0D%0AeHAtYm94IHsKICAgICAgICAgICAgc3Ryb2tlOiAjOTA4YzgzOwogICAgICAgICAgICBzdHJva2Ut%0D%0AZGFzaGFycmF5OiA2LDI7CiAgICAgICAgICAgIHN0cm9rZS13aWR0aDogMnB4OwogICAgICAgICAg%0D%0AICBmaWxsLW9wYWNpdHk6IDA7IH0KICAgICAgICAgIAogICAgICAgICAgLnF1b3RlIHsKICAgICAg%0D%0AICAgICAgZmlsbDogIzkwOGM4MzsgfQogICAgICAgICAgPC9zdHlsZT4KICAgICAgICAgICAgICA8%0D%0AL2RlZnM+CiAgICAgICAgICAgICAgPG1ldGFkYXRhPgogICAgICAgICAgICAgICAgPHJkZjpyZGY+%0D%0ACiAgICAgICAgICAgICAgICAgIDxjYzpsaWNlbnNlIHJkZjphYm91dD0iaHR0cDovL2NyZWF0aXZl%0D%0AY29tbW9ucy5vcmcvbGljZW5zZXMvYnkvMy4wLyI+CiAgICAgICAgICAgICAgICAgICAgPGNjOnBl%0D%0Acm1pdHMgcmRmOnJlc291cmNlPSJodHRwOi8vY3JlYXRpdmVjb21tb25zLm9yZy9ucyNSZXByb2R1%0D%0AY3Rpb24iPjwvY2M6cGVybWl0cz4KICAgICAgICAgICAgICAgICAgICA8Y2M6cGVybWl0cyByZGY6%0D%0AcmVzb3VyY2U9Imh0dHA6Ly9jcmVhdGl2ZWNvbW1vbnMub3JnL25zI0Rpc3RyaWJ1dGlvbiI+PC9j%0D%0AYzpwZXJtaXRzPgogICAgICAgICAgICAgICAgICAgIDxjYzpyZXF1aXJlcyByZGY6cmVzb3VyY2U9%0D%0AImh0dHA6Ly9jcmVhdGl2ZWNvbW1vbnMub3JnL25zI05vdGljZSI+PC9jYzpyZXF1aXJlcz4KICAg%0D%0AICAgICAgICAgICAgICAgICA8Y2M6cmVxdWlyZXMgcmRmOnJlc291cmNlPSJodHRwOi8vY3JlYXRp%0D%0AdmVjb21tb25zLm9yZy9ucyNBdHRyaWJ1dGlvbiI+PC9jYzpyZXF1aXJlcz4KICAgICAgICAgICAg%0D%0AICAgICAgICA8Y2M6cGVybWl0cyByZGY6cmVzb3VyY2U9Imh0dHA6Ly9jcmVhdGl2ZWNvbW1vbnMu%0D%0Ab3JnL25zI0Rlcml2YXRpdmVXb3JrcyI+PC9jYzpwZXJtaXRzPgogICAgICAgICAgICAgICAgICA8%0D%0AL2NjOmxpY2Vuc2U+CiAgICAgICAgICAgICAgICA8L3JkZjpyZGY+CiAgICAgICAgICAgICAgPC9t%0D%0AZXRhZGF0YT4KICAgICAgICAgICAgPGRlc2M+Q3JlYXRlZCB3aXRoIFNuYXA8L2Rlc2M+PGcgY2xh%0D%0Ac3M9InJvb3QiIHRyYW5zZm9ybT0ibWF0cml4KDEsMCwwLDEsMTUsMTApIj48ZyBjbGFzcz0icmVn%0D%0AZXhwIiB0cmFuc2Zvcm09Im1hdHJpeCgxLDAsMCwxLDEwLDApIj48cGF0aCBkPSJNMTAsMjJxMCwt%0D%0AMTAgMTAsLTEwTTc4LjY4NzUsMjJxMCwtMTAgLTEwLC0xME0wLDU1LjVjMTAsMCAxMCwtMTQuNSAy%0D%0AMCwtMTQuNU04OC42ODc1LDU1LjVjLTEwLDAgLTEwLC0xNC41IC0yMCwtMTQuNU0wLDU1LjVjMTAs%0D%0AMCAxMCwxNC41IDIwLDE0LjVNODguNjg3NSw1NS41Yy0xMCwwIC0xMCwxNC41IC0yMCwxNC41TTEw%0D%0ALDg5cTAsMTAgMTAsMTBNNzguNjg3NSw4OXEwLDEwIC0xMCwxME0wLDU1LjVxMTAsMCAxMCwtMTBW%0D%0AMjJNODguNjg3NSw1NS41cS0xMCwwIC0xMCwtMTBWMjJNMCw1NS41cTEwLDAgMTAsMTBWODlNODgu%0D%0ANjg3NSw1NS41cS0xMCwwIC0xMCwxMFY4OSI+PC9wYXRoPjxnIHRyYW5zZm9ybT0ibWF0cml4KDEs%0D%0AMCwwLDEsMjAsMCkiIGNsYXNzPSJyZWdleHAtbWF0Y2hlcyI+PHBhdGggZD0iTTAsMTJoNC41NTQ3%0D%0ATTQ0LjEzMjgyNSwxMkg0OC42ODc1TTAsNDFoNi42NzE5TTQyLjAxNTY1LDQxSDQ4LjY4NzVNMCw3%0D%0AMGgwTTQ4LjY4NzUsNzBINDguNjg3NU0wLDk5aDQuMjE4OE00NC40Njg4LDk5SDQ4LjY4NzUiPjwv%0D%0AcGF0aD48ZyBjbGFzcz0ibWF0Y2ggbWF0Y2gtZnJhZ21lbnQgbGl0ZXJhbCIgdHJhbnNmb3JtPSJt%0D%0AYXRyaXgoMSwwLDAsMSw0LjU1NDcsMCkiPjxnIGNsYXNzPSJsYWJlbCI+PHJlY3Qgd2lkdGg9IjM5%0D%0ALjU3ODEyNSIgaGVpZ2h0PSIyNCIgcng9IjMiIHJ5PSIzIj48L3JlY3Q+PHRleHQgeD0iMCIgeT0i%0D%0AMCIgdHJhbnNmb3JtPSJtYXRyaXgoMSwwLDAsMSw1LDE3KSI+PHRzcGFuIGNsYXNzPSJxdW90ZSI+%0D%0A4oCcPC90c3Bhbj48dHNwYW4+WWVzPC90c3Bhbj48dHNwYW4gY2xhc3M9InF1b3RlIj7igJ08L3Rz%0D%0AcGFuPjwvdGV4dD48L2c+PC9nPjxnIGNsYXNzPSJtYXRjaCBtYXRjaC1mcmFnbWVudCBsaXRlcmFs%0D%0AIiB0cmFuc2Zvcm09Im1hdHJpeCgxLDAsMCwxLDYuNjcxOSwyOSkiPjxnIGNsYXNzPSJsYWJlbCI+%0D%0APHJlY3Qgd2lkdGg9IjM1LjM0Mzc1IiBoZWlnaHQ9IjI0IiByeD0iMyIgcnk9IjMiPjwvcmVjdD48%0D%0AdGV4dCB4PSIwIiB5PSIwIiB0cmFuc2Zvcm09Im1hdHJpeCgxLDAsMCwxLDUsMTcpIj48dHNwYW4g%0D%0AY2xhc3M9InF1b3RlIj7igJw8L3RzcGFuPjx0c3Bhbj5ObzwvdHNwYW4+PHRzcGFuIGNsYXNzPSJx%0D%0AdW90ZSI+4oCdPC90c3Bhbj48L3RleHQ+PC9nPjwvZz48ZyBjbGFzcz0ibWF0Y2ggbWF0Y2gtZnJh%0D%0AZ21lbnQgbGl0ZXJhbCIgdHJhbnNmb3JtPSJtYXRyaXgoMSwwLDAsMSwwLDU4KSI+PGcgY2xhc3M9%0D%0AImxhYmVsIj48cmVjdCB3aWR0aD0iNDguNjg3NSIgaGVpZ2h0PSIyNCIgcng9IjMiIHJ5PSIzIj48%0D%0AL3JlY3Q+PHRleHQgeD0iMCIgeT0iMCIgdHJhbnNmb3JtPSJtYXRyaXgoMSwwLDAsMSw1LDE3KSI+%0D%0APHRzcGFuIGNsYXNzPSJxdW90ZSI+4oCcPC90c3Bhbj48dHNwYW4+TmFkYTwvdHNwYW4+PHRzcGFu%0D%0AIGNsYXNzPSJxdW90ZSI+4oCdPC90c3Bhbj48L3RleHQ+PC9nPjwvZz48ZyBjbGFzcz0ibWF0Y2gg%0D%0AbWF0Y2gtZnJhZ21lbnQgbGl0ZXJhbCIgdHJhbnNmb3JtPSJtYXRyaXgoMSwwLDAsMSw0LjIxODgs%0D%0AODcpIj48ZyBjbGFzcz0ibGFiZWwiPjxyZWN0IHdpZHRoPSI0MC4yNSIgaGVpZ2h0PSIyNCIgcng9%0D%0AIjMiIHJ5PSIzIj48L3JlY3Q+PHRleHQgeD0iMCIgeT0iMCIgdHJhbnNmb3JtPSJtYXRyaXgoMSww%0D%0ALDAsMSw1LDE3KSI+PHRzcGFuIGNsYXNzPSJxdW90ZSI+4oCcPC90c3Bhbj48dHNwYW4+WWVwPC90%0D%0Ac3Bhbj48dHNwYW4gY2xhc3M9InF1b3RlIj7igJ08L3RzcGFuPjwvdGV4dD48L2c+PC9nPjwvZz48%0D%0AL2c+PHBhdGggZD0iTTEwLDU1LjVIME05OC42ODc1LDU1LjVIMTA4LjY4NzUiPjwvcGF0aD48Y2ly%0D%0AY2xlIGN4PSIwIiBjeT0iNTUuNSIgcj0iNSI+PC9jaXJjbGU+PGNpcmNsZSBjeD0iMTA4LjY4NzUi%0D%0AIGN5PSI1NS41IiByPSI1Ij48L2NpcmNsZT48L2c+PC9zdmc+CiAgICAgICAgICA=)