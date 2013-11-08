To set up the development environment on your windows pc follow these steps: 

1. Install ruby. See RubyInstaller: [https://www.ruby-lang.org/en/downloads/](https://www.ruby-lang.org/en/downloads/)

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

3. Install node.js
  1. [http://chocolatey.org/](http://chocolatey.org/)
  2. [http://chocolatey.org/packages/nodejs.install](http://chocolatey.org/packages/nodejs.install)

4. Install Grunt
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