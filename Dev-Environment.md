
***

### Technologies
* Compass
* Grunt
* Html Hint
* JS Hint
* JS Uglify

In order to ease the development of the html emails there is a **Grunt** project in the root of the code that is in charge of the following tasks: 
* Compile the **compass** project and generate the css file each time that a change is detected in any of the compass files. 
* Run **htmlhint** each time that a change is detected in any of the html files (this validates the structure and best practices in the html, see the output in the console).
* Run **jshint** every time that a change is detected in any of the .js files located in js/main. The output will be in js/main/errors.log
* Create a minified version (js/main.min.js) of all the .js files in js/main each time that a change is detected in any of the files. 

