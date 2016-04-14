# Incremental regexp

## Introduction

This package is not meant to replace Javascript's regular expression capability. Its purpose is to support some special cases that I have not found in any RegExp library.

JavaScript has a very fast robust [Regular Expression](https://en.wikipedia.org/wiki/Regular_expression) capability. Indeed it is so useful and fast it is used in most string processing applications, parsers... Using regular expressions is usually much faster than iterative character by character processing. Secondly it is quite challenging to build a robust regular expression package. So what foolishness inspired to build a regular expression parser in JavaScript and why would anybody want to use this 