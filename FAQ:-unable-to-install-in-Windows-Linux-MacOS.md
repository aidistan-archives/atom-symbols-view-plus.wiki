One of our dependencies, `atom/node-ctags`, depends `node-gyp` to build a native Node.js addon, which needs a proper python interpreter and a working C++ builder.

Here is [a complete guide](https://github.com/nodejs/node-gyp#installation) provided by `nodejs/node-gyp` to solve this.