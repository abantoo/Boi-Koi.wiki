We've chosen JSdoc as or documentation tool for our project. JSDoc is a documentation generator for JS. It exports documentation in an HTML file. It integrates well with text editors. [For more about JSDoc](https://jsdoc.app/about-getting-started.html) <br/>

Some basic instruction:<br/>
* Write _/**...*/_ to start a jsdoc comment.
* Write inside _*_ mark to add lines in the comments.
* to Add type and description about a parmeter write in this format inside comment *@param {type} varname details*  
* To install jsdoc using **npm**, write in the *terminal* : **npm install jsdoc**<br/>
* To generate documentation, go to the directory where the code is in and write in the terminal: **jsdoc code.js**   
<br/>
*  In case there is a problem in linux related to directory, use **jsdoc -d=<directory> code.js**<br/>

JSdoc will generate an HTML file for the js file that will have the same name as the js file but with HTML extension, and can be found inside **Out** directory.<br/>

To find more tags of JSDoc, [visit here](https://jsdoc.app/index.html#block-tags)

* [Example code documentaion by JSDoc](https://github.com/abantoo/Boi-Koi/blob/master/JSDoc_%20Source_%20TestingJSdoc.js.pdf)