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
```JavaScript
let page = fs.readFileSync('./html_templates/' + template_file);
````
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
}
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
```XML
<content>
    <div class="left"></div>
    <div class="center logo"></div>
    <div class="right"></div>
</content>
```

Now that everything is ready, we can finally get to the loadHeader function, which is where inserting the header takes place.

First, make a call to the get_header() function so that we can load the data.
In the callback, define a new function which will recieved the parsed header as input.
```JavaScript
get_header()
    .then(function (header) {

    });
```

Now we need to extract the div elements from the page body. This is done with 
```JavaScript
let data = pageJson.html.body[0].div;
```
which returns an array of div elements for us.

Next, iterate over each of these elements and check if that nodes id is equal to "header". This can be done as follows:

```JavaScript
for(let i = 0; i < data.length; i++){
    let node = data[i];
    if(node['$'].id === "header"){

    }
}
```
> attributes are stored in the '$' element, content is stored in the '_' element, and children are stored as an array under the childs name (eg `div: [/*stuff here*/]`)

Inside this if statement, we want to get the header content, iterate over all the elements, and add them to our current div node as follows:
```JavaScript
let header_content = header.content;
let elements = Object.keys(header_content);
for(let i = 0; i < elements.length; i++){
    let key = elements[i];
    node[key] = header_content[key];
}
```
and finally save it to the data variable and break
```JavaScript
data[i] = node;
break;
```

Now, at the end of the for loop, save the data to the main page and resolve it back to the client.
```JavaScript
pageJson.html.body[0].div = data;
resolve(pageJson);
```
You are now done with this file, and are ready to call it from your index page
> note, you can add a catch call to alert you if the header file is invalid xml, although this should not be a problem outside of development.

## Final call
Back in your index.js file, just after checking for an error, add the following line to call the functions we just created:
```JavaScript
pageData = await header_loader.loadHeader(pageData);
```

And now you are done! You will need to add a css file to your index page (just drop it in ./pages/, an example is shown below) to see anything, but it should be dynamically loading your header into the page!

# Full Code
## /examples/page_utils
Import the header file with `let header = require('/path/to/load_page_header.js');` and call `header.loadHeader(parsedPageXML)` to load a header dynamically.

## /pages/index.js
```JavaScript
exports.dynamic = true;

/**
 @URL: /
 @param:  N/A

 @response_code 200

 @return    Home Page to be shown to the client.
 */

const fs = require("fs");
const template_file = "index.html";

//Page and XML data
const header_loader = require("../page_utils/load_page_header.js");
const xml2js = require('xml2js');
const parser = new xml2js.Parser();
const builder = new xml2js.Builder({headless:true, renderOpts:{pretty: true, allowEmpty: true} });

exports.eval = async function (post) {
    return new Promise((resolve, reject) => {
        //load and parse the page
        let page = fs.readFileSync('./html_templates/' + template_file);
        parser.parseString(page, async function (err, pageData) {
            //handle errors
            if(err){
                console.err(err);
                return resolve({responseCode: 500, response: "Internal Server Error"})
            }
            //load in the header
            pageData = await header_loader.loadHeader(pageData);

            //build the html document, and resolve to client
            let xml = builder.buildObject(pageData);
            xml = "<!DOCTYPE html>\n" + xml;
            return resolve({responseCode: 200, response: xml});
        });
    });
}
```

## /pages/css/main.css
```CSS
html body{
    width: calc(100% - 10px);
    height: 100%;
    background: purple;
}


.table{
    display: table;
}

.left{
    display: inline-flex;
    width: 33%;
    height: 100%;
    background: red;
}

.center{
    display: inline-flex;
    width: 34%;
    height: 100%;
    background: green;
}

.right{
    display: inline-flex;
    width: 33%;
    height: 100%;
    background: blue;
}

.logo{
    background: url("/src/img/logo.png");
    background-repeat: no-repeat;
    background-position: center;
    background-size: contain;
}
```

## /src/img/logo.png
Create your own! Mine was 250px by 50px

## /html_templates/index.html
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"/>
    <title>Index</title>
    <link rel="stylesheet" href="css/main.css"/>
</head>
<body>

<div id="header" class="table"></div>

</body>
</html>
```

## /html_templates/header.xml
```XML
<content>
    <div class="left"></div>
    <div class="center logo"></div>
    <div class="right"></div>
</content>
```

## /page_utils/load_page_header.js
```JavaScript
const fs = require('fs');
const xml2js = require('xml2js');
const parser = new xml2js.Parser();

get_header = async function() {
    let xml_str = fs.readFileSync('./html_templates/header.xml');

    return new Promise((resolve, reject) => {
        parser.parseString(xml_str, function (err, jsonDat) {
            if(err){
                console.err(err);
                return reject(err);
            }
            return resolve(jsonDat);
        });
    });
}

exports.loadHeader = async function(pageJson){
    return new Promise((resolve, reject) => {
        get_header()
            .then(function (header) {
                //get all div elements from the page body
                let data = pageJson.html.body[0].div;

                //iterate over each div element, and find one with the id "header"
                for(let i = 0; i < data.length; i++){
                    let node = data[i];
                    if(node['$'].id === "header"){
                        //This is where our header goes.
                        //get the data in our content tag
                        let header_content = header.content;
                        //It will return an array of nodes. We want to loop over this and add them to the page
                        let elements = Object.keys(header_content);
                        for(let i = 0; i < elements.length; i++){
                            //get current elm key
                            let key = elements[i];
                            //set the value of that key to the one in our header
                            node[key] = header_content[key];
                        }
                        //save this node to the page data
                        data[i] = node;
                        break;//there is only one header
                    }
                }

                //put the page data back in the page
                pageJson.html.body[0].div = data;
                //return it to client
                resolve(pageJson);
            }).catch(function (err) {
                resolve(pageJson);
            });
    });
}
```