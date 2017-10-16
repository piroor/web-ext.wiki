First, install the original `web-ext` normally.

```bash
$ sudo npm install -g web-ext
```

Then clone this modified version and build it.

```bash
$ git clone https://github.com/piroor/web-ext.git
$ cd web-ext
$ git checkout for-dogfooding
$ npm install .
$ node_modules/.bin/grunt build
```

On Windows, you'll need to run `node_modules\.bin\grunt build` instead.

Finally, copy built files to the location of originals. For example:

```bash
$ sudo cp dist/web-ext* /usr/local/lib/node_modules/web-ext/dist/
```

On Windows, you'll need to copy files to different location like:

```
> copy dist\web-ext* %AppData%\npm\web-ext\dist\
```

Now you can run Firefox with multiple addons from their source, with static profile.

```bash
$ web-ext run --firefox=/full/path/to/firefox \
              --keep-profile-changes-completely \
              --source-dir=/full/path/to/addon1,/full/path/to/addon2,/full/path/to/addon3
```

Note that you need to specify all paths as full paths.