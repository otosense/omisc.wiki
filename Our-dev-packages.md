All python tools mentioned below are registered with pypi under the same name, so are 
"pip installable", meaning you just need to do a 
```
pip install PKGNAME
```
for the `PKGNAME` you want to try out!)

# Data tools

## py2store
Storage CRUD how and where you want it.

List, read, write, and delete data in a structured data source/target, as if manipulating simple python builtins (dicts, lists), or through the interface you want to interact with, with configuration or physical particularities out of the way. Also, being able to change these particularities without having to change the business-logic code.

[more info](https://github.com/i2mint/py2store/blob/master/README.md)

Note: py2store doesn't require any third party libraries to function, except if using specialized tools (like mongoDB, sql, audio tools...). It's pure builtin python (so very light weight). On the other hand if you try to use a specialized tool, you'll have to pip install the dependencies yourself.

Note: py2store is in the process of being broken up in smaller pieces to make it even more light weight, and separate specialized tools as separate add-ons.


### dol
The core of py2store [more info](https://github.com/i2mint/dol)

### mongodol
py2store for mongoDB [more info](https://github.com/i2mint/mongodol)

### hear
py2store for audio [more info](https://github.com/otosense/hear)

### Other dols

Checking [i2mint](https://github.com/i2mint) and search for "dol".
There's plenty more dols for different backends (s3, sql, redis, dropbox, arango, etc.)

## lined
Nibble utils to build pipelines.

[more info](https://github.com/otosense/lined/blob/master/README.md)

## stream2py
Bring data streams to python, with ease.

[more info](https://i2mint.github.io/stream2py/index.html)

## creek
Simple streams facade.

[more info](https://github.com/i2mint/creek)

## taped
Python's serene audio accessor. Builds on stream2py, specializing to audio streams.

[more info](https://github.com/otosense/taped)

# UI and viz

## oui
Reusable UI components for JavaScript with Python interfaces [more info](https://github.com/otosense/oui)

For example:
[multi_time_vis](https://github.com/otosense/oui/blob/master/oui/multi_time_vis/README.md)
[splatters](https://github.com/otosense/oui/tree/master/oui/splatter)

## oplot

Plotting tools for audio ML [more info](https://github.com/otosense/oplot)

# Deployment tools

## py2http
Dispatching Python functions as http services.

[more info](https://github.com/i2mint/py2http/blob/master/README.md)

Note: Also worth mentioning [py2api](https://github.com/i2mint/py2api/blob/master/README.md), 
the original version of py2http. It's less flexible, but at the time or writing this, 
still has useful stuff not yet transferred. Namely, it has more documentation and examples.

## http2py
Tools to create python binders to http web services. Here, we develop python data access to web content through http request such as web services or web pages.

[more info](https://github.com/i2mint/http2py/blob/master/README.md)

## http2js
http2py, but for... JS instead of python.

[more info](https://github.com/i2mint/http2js/blob/master/README.md)

## wads
Project setup and packaging [more info](https://github.com/i2mint/wads)

## epythet
Documentation tools [more info](https://github.com/i2mint/epythet)

# Testing

## hum
Audio generation for testing [more info](https://github.com/otosense/hum)

## forged
Non-audio data generation for testing [more info](https://github.com/otosense/forged)

## tested
Utils for testing [more info](https://github.com/i2mint/tested)

# Etc

## i2
Builtin utils for i2i meta programming [more info](https://github.com/i2mint/epythet)

## linkup
Making mappings (e.g. dict) operable [more info](https://github.com/otosense/linkup)

## atypes
Abstractions for signal machine learning [more info](https://github.com/otosense/atypes)

## isee
CI tools [more info](https://github.com/i2mint/isee)

## umpyre
Code analysis and quality metrics [more info](https://github.com/i2mint/umpyre)

## py2json
Json serialization tools [more info](https://github.com/i2mint/py2json)


