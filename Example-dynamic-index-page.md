> requires xml2js

# Setup
Create an index.js file in `/pages/`. This is the root folder for your site.

Set up your file by adding the following code, which tells the server it is a dynamic page, and creates a function to generate the page.
```JavaScript
exports.dynamic = true;
/**
 @URL: /
 @param:  N/A

 @response_code 200

 @return    Home Page to be shown to the client.
 */

exports.eval = async function (post) {
    return {responseCode: 501, response: "not implemented"};
}
```


# Importing a template HTML file
Now that we have our file set up, we can start writing code.

First we are going to define all our constants. These will go outside our eval function like so:
```JavaScript
...
const fs = require("fs");
const template_file = "index.html";

exports.eval = async function (post) {
...
```
You can also call your "index.html" whatever you want, but I suggest keeping it as index.html so you dont get confused. Also, it is important that you only define constants up here to prevent any security issues.

Now, at the top of your eval function, add the following line
`let page = fs.readFileSync('./html_templates/' + template_file);`
which will read the contents of your template file and place them into a variable named `page`. You can now update your response code to 200 and the response to be equal to page like so:
`{responseCode: 200, response: page}`.

If you try to run this now, however, it will throw an error as we havent actually created a template file yet. To do this create a directory in the app_server root directory named `html_templates` and in here create an index.html file.
Open up the file and create your template here. For my example, I am using the following code:
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"/>
    <title>Index</title>
</head>
<body>
    <div id="header" class="table"></div>
    <h1>Welcome to my site!</h1>
</body>
</html>
```

You can now connect to your server (by default, it should be running on localhost:8080) and it should return "Welcome to my site!"! This means now we can get to the dynamic parts :D

# Loading xml into your document dynamically
For almost all cases, you are going to want to first parse your xml file so that you can work with it easier. A simple library I found useful for this was [xml2js](https://github.com/Leonidas-from-XIV/node-xml2js) which I reccommend.

For my example, I am going to be loading a header into the page dynamically (hence the div tag with the id "header"). This would allow you to use the same header on multiple pages and still be able to update it easily.

Firstly, we are going to want to add a few more constants to the top of our file to manage the header and xml parsing.

The two new libraries we need to add are:
```JavaScript
const xml2js = require('xml2js');
const header_loader = require("../page_utils/load_page_header.js");//We will build this one soon!
```
After these, we will want to initialise the xml parser and builder as follows:
```JavaScript
const parser = new xml2js.Parser();
const builder = new xml2js.Builder({headless:true, renderOpts:{pretty: true, allowEmpty: true} });
```
> note, the params for the builder allow it to render as html and not xml. For more info, see the package page linked above


Now, in the eval function, we need to parse the pageData read from the template file. This is done with a callback, so we also need to return a promise to the request_manager. To do this, all we need to do is add the following lines to our eval function so that it looks like this.
```JavaScript
exports.eval = async function (post) {
    let page = fs.readFileSync('./html_templates/' + template_file);

    return new Promise((resolve, reject) => {
        parser.parseString(page, async function (err, pageData) {
           //we will add the return values back in here in the next step
        });
    });
```
We should first check if there was an error parsing the data. If there was, we should stop and return an error message to the client as follows
```JavaScript
            if(err){
                console.err(err);
                return resolve({responseCode: 500, response: "Internal Server Error"})
            }
```
We should also add in code to build the page data at the end, so that we know we are returning something to the client. We do this with the following code, which currently will return the unedited page data as html.
```JavaScript
            let xml = builder.buildObject(pageData);
            xml = "<!DOCTYPE html>\n" + xml;
            return resolve({responseCode: 200, response: xml});
```

## The header Loader
Now that our handler is ready to handle xml data, we are going to create a file which will load the header for us. This will allow us to utilise it on multiple pages. 

First, we need to create a file at `./page_utils/load_page_header.js` and open it up.
At the top, add the following constants
```JavaScript
const fs = require('fs');
const xml2js = require('xml2js');
const parser = new xml2js.Parser();
```
and create two functions as follows
```JavaScript
get_header = async function() {
    return new Promise((resolve, reject) => {

    });
}

exports.loadHeader = async function(pageJson){
    return new Promise((resolve, reject) => {

    });
}
```

in the get_header functions promise, we will need to read a file that will contain our page header, and parse it as we did with the main page. This uses much of the same code and can be done like so:
```JavaScript
    let xml_str = fs.readFileSync('./html_templates/header.xml');
    parser.parseString(xml_str, function (err, jsonDat) {
        if(err){
            console.err(err);
            return reject(err);
        }
        return resolve(jsonDat);
    });
```

We must also create an xml file to read the header from. Create one in our templates folder, and name it header.xml. Inside this file, create a content tag and design a header inside it. I chose to have it like this: