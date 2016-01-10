# General Architecture

Backend: Use Flask to run a "RESTful" API, ie that the flask app is only responsible for managing the data model & database. User interaction, form validation, and user views are all handled by the front end framework. Allows for multiple possible front ends (web or app).

Front end framework: A javascript framework that provides interactivity, form validation, and fires off AJAX requests for data from the backend api.

Possible tutorials:
* http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask
http://blog.miguelgrinberg.com/post/writing-a-javascript-rest-client
* http://blog.miguelgrinberg.com/post/designing-a-restful-api-using-flask-restful
* http://blog.miguelgrinberg.com/post/restful-authentication-with-flask

# Front end options

AJAX is the process of sending & receiving info from the server.

jQuery & Angular.js both handle AJAX. Both also provide tools for manipulating the DOM.

Angularjs is a "framework" that enforces MVC on the client side. Flask would handle the database and provide a "RESTful" API, ie being responsible for updating the data model. Angularjs, in javascript, has its own controller and url router. This factors front-end from back-end. It can also be used with Bootstrap for presentation things.

Bootstrap JS uses jQuery to manipulate the DOM. Foundation for Apps (by ZURB) uses Angular.js.

Angular.js apps can use Bootstrap for CSS. There are also examples for using Angular.js with Flask. I've completed the tutorial at codeschool.com, and I think Angular.js is a great option. JSON queries via $http.get(...).success().fail() interface, and no explicit DOM manipulation. 



Tutorials & References:

jQuery vs Angular: http://stackoverflow.com/questions/18414012/what-does-angularjs-do-better-than-jquery

Flask + jQuery: 
* http://flask.pocoo.org/docs/0.10/patterns/jquery/
* http://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-xv-ajax

Angular.js tutorial linked from the realpython tutorial: https://github.com/mjhea0/thinkful-angular
Flask + Angular.js: 
* https://realpython.com/blog/python/flask-by-example-part-1-project-setup/
* http://codehandbook.org/creating-an-angularjs-app-powered-by-python-flask-restful-api/

Apparently, jinja and angular use "{{ }}" for variables, causing problems. This can be fixed: http://flask-triangle.readthedocs.org/en/develop/tutorial/part1.html

# Bootstrapping Options

 https://github.com/shea256/flask-app-generator