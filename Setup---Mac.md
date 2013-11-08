To set up the development environment on your Mac follow these steps: 

1. Install the Xcode Command Line Tools (this will install brew, git, ruby and others). Step by step guide [here](http://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/)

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
```
$ compass -v
```

4. Install node.js
```
$ brew install node
```

5. Install the npm (node packages manager)
```
curl hhtps://npmjs.org/install.sh | sh
```

6. Install Grunt
```
$ npm install -g grunt-cli
```

8. Go to your `<dev-path>` (where you downloaded the code)
```
$ cd <dev-path>
```

9. Install the packages required by grunt (this can take some minutes)
```
$ npm install
```

10. Run grunt
```
$ grunt
```

11. If you see the following message: `Running watch task` it meas that you are ready to go. If not, check again. 