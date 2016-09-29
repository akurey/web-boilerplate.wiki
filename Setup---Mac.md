To set up the development environment on your Mac follow these steps: 

1. Install the Xcode Command Line Tools (this will install brew, git, ruby and others). Step by step guide [here](http://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/). If you are using Mavericks OS, you can follow [this instructions](http://www.computersnyou.com/2025/2013/06/install-command-line-tools-in-osx-10-9-mavericks-how-to/)

2. Check that you already have ruby installed: 
```
$ ruby -v
```

3. Install compass: 
```
$ sudo gem update --system
```
```
$ sudo gem install compass
```

(For El Capitan):
$ sudo gem install -n /usr/local/bin compass
```
```
$ compass -v
```

4. Install node.js
```
$ brew install node
```

5. Install the npm (node packages manager)
```
curl https://npmjs.org/install.sh | sh
```

6. Install Gulp
```
$ npm install --save gulp-install

(For El Capitan):
$ npm install --global gulp-cli
```

8. Go to your `<dev-path>` (where you downloaded the code)
```
$ cd <dev-path>
```

9. Install the packages required by gulp (this can take some minutes)
```
$ npm install
```

10. Run gulp for development
```
$ gulp serve
```

11. Create the production version

```
$ gulp
```