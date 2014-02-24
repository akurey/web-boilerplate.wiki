To set up the development environment on your windows pc follow these steps: 

1. Install ruby. See RubyInstaller: [https://www.ruby-lang.org/en/downloads/](https://www.ruby-lang.org/en/downloads/). 

2. Install the Ruby DevKit from http://rubyinstaller.org/downloads/ and follow the instructions on the Quick Start section on https://github.com/oneclick/rubyinstaller/wiki/Development-Kit 

2. Install compass: 
```
$ gem update --system
```
```
$ gem install compass
```
```
$ compass -v
```

3. Download and install NodeJs from the following URL http://nodejs.org/download/

4. Open a command prompt console, go the NodeJS\bin folder and install Grunt with the following command
```
$ npm install -g grunt-cli
```

5. Go to your `<dev-path>` (where you downloaded the code)
```
$ cd <dev-path>
```

6. Install the packages required by grunt (this can take some minutes)
```
$ npm install
```

7. Run grunt
```
$ grunt
```

11. If you see the following message: `Running watch task` it meas that you are ready to go. If not, check again. 