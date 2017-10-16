First, install the original `web-ext` normally.

```bash
$ npm install -g web-ext
```

Then clone this modified version and build it.

```bash
$ git clone https://github.com/piroor/web-ext.git
$ cd web-ext
$ git checkout for-dogfooding
$ npm install .
$ node_modules/.bin/grunt build
```

Finally, copy modified files to the original one. For example:

```bash
$ sudo cp ./dist/web-ext* /usr/local/lib/node_modules/web-ext/dist/
```
