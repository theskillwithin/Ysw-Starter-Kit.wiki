Welcome to the Ysw-Starter-Kit wiki!  

configured for use with Prepros  

When doing the front-end Jade is used to add the head/header/footer for each page, so when you move onto item page or section page simply make a copy of index.html to preserve the imported headers.  Easy for prototyping front-end.   
( Do you even Jade bro? https://www.youtube.com/watch?v=wzAWI9h3q18 )  


asset file => file location after compile/concat  

# **Assets ** 
This is great because in sass and js import, if you don't import it then the compile doesn't put it into lib/xxxx so could store as many assets as you want and turn on and off at will.

## JS
Main JS file assets/js/ysw-core-scripts.js  => lib/xxxx/ysw-core-scripts.js  
use the following to concat your js into ysw-core-scripts  
```
//@prepros-append second.js  
//@prepros-prepend second.js  
///Globbing can be used to prepend or append all js files in alphabetical order.  
//@prepros-prepend folder/*.js  
```

## **CSS  **

main css:  ysw-styles.css => lib/xxxx/ysw-core-scripts.js  
(checkout css ysw-checkout.sass  => lib/xxxx/ysw-checkout.css)  


Variables: assets/css/_vars.sass  