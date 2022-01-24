* Binary/Hexadecimal, Bit, Nibble, Byte
  * Binary and Hexadecimal are both numbering systems that process information by sequences of 1 and 0 (binary) or by bits. 
  * Bits are the most basic unit of information and is a binary digit
  * Nibble is ½ of a byte, or 4 bits
  * Byte is a data unit that is 8 bits long
  * Example code: ```function getBits() {
    let bits = "";
    for(let i = 0; i < BITS; i++) {
      bits = bits + document.getElementById('digit' + i).value;
    }
    return bits;```
* Data, [Data Abstraction](https://github.com/samayass/flask_portfolio/commit/b3366dbb9d8228090746ac992f8b7d90695f255b#:~:text=let%20time%20%3D%20new,sec%20%3D%20time.getSeconds()%3B)
  * Data - information (e.g. text/string, number/integer, characters, boolean/true or false, pictures, videos, sound, etc.)
  * Data Abstraction - simplification of complexity of data; hide the details to make it easier to develop and maintain a program
* Lossless/Lossy Compression
  * Lossless Compression allows the original data to be perfectly reconstructed from the compressed data
  * In Lossy Compression the size of the compressed data is reduced by eliminating unnecessary info from the original data
  * ![pic](https://gisgeography.com/wp-content/uploads/2015/09/Lossy-vs-Lossless-334x425.png)
* Metadata
  * Data that provides basic information about other data
  * ![pic](https://www.claravine.com/wp-content/uploads/2020/12/what-is-content-metadata_v2-1024x577.jpg)
* Computer Network, Parallel/Distributed computing
  * Computer network is when multiple computers share resources (provided by network nodes)
  * Parallel computing process tasks in a single computer using multiple processors 
  * Distributed computing links multiple servers in a network in order to share data/coordinate processing power
  * ![pic](https://www.oreilly.com/library/view/distributed-computing-in/9781787126992/assets/e1153739-f551-4f1f-a44a-8effcd193099.png)
* Protocol, TCP/IP, HTTP, [GET](https://github.com/samayass/flask_portfolio/blob/403e7dd4e39b8fee75f6f3aadb61474bc8a35ce4/templates/pranavi.html#L70-L81), [POST](https://github.com/samayass/flask_portfolio/blob/main/templates/search.html#:~:text=%7D%3B-,//%20fetch%20call%20with%20header%20options,%7D)
  * TCP/IP are communication protocols used to connect computer systems in a network
  * Transmission Control Protocol (TCP) 
  * Internet Protocol (IP)
  * Hypertext Transfer Protocol (HTTP) is a member of the TCP/IP family
  * GET : requests the data from a specified resource
  * POST : submits process data to a specified resource
* Library, Dependencies, [Import](https://github.com/samayass/flask_portfolio/blob/403e7dd4e39b8fee75f6f3aadb61474bc8a35ce4/main.py#L1-L6)
  * A library is a resource that contains a collection of prewritten code or documentation that helps users with tasks
  * Dependencies (aka coupling) is when an object can use the function of another object
  * Import allows one to use data from another application by transferring the data to another one. 
* [Web API](https://github.com/samayass/flask_portfolio/blob/403e7dd4e39b8fee75f6f3aadb61474bc8a35ce4/templates/pranavi.html#L70-L87), REST, [FETCH](https://github.com/samayass/flask_portfolio/blob/db0a54777f419dee2bddd8d7471906cbbc895771/templates/saathvika.html#L17), Async, [Request, Response](https://github.com/samayass/flask_portfolio/blob/403e7dd4e39b8fee75f6f3aadb61474bc8a35ce4/crud/app_crud.py#L133-L153)
  * Web API (application programming interface) is an interface with functions that allow programmers to have specific features/data
  * REST (representational state transfer) API conforms to the constraints of REST style and allows for interaction with RESTful web services
  * FETCH API simply is a fetching resources interface that accesses/manipulates resources asynchronously across a network
  * Async API is a application programming interface that returns data for requests at a later time, it executes along with the program and when the call returns, a “callback” function is executed
  * API request is when an API provides a structured path for the application to gain the capabilities of another application
  * API response is the response to the request that is sent, a message the server receives
* [Blueprints](https://github.com/samayass/flask_portfolio/blob/db0a54777f419dee2bddd8d7471906cbbc895771/crud/app_crud.py#L8-L12)
  * A way to construct or extend an application, makes sure code is cleaner, and that main.py doesn't get cluttered
  * Good for organizing larger projects and adding prefixes and subdomains to urls
* MVC
  * The “model, view, control” design pattern which is used to describe the relationship between user interfaces and databases
  * ![pic](https://www.researchgate.net/profile/Mjm-Razi-2/publication/328716094/figure/fig2/AS:688713864597504@1541213589083/Interaction-within-MVC-pattern-The-Model-component-correlates-with-all-the-data-related.ppm)
* [Code Sequence](https://github.com/samayass/flask_portfolio/blob/main/templates/crudtable.html#:~:text=%3C!%2D%2D%20Loop%20through%20rows,%7B%25%20endfor%20%25%7D), [Procedures/Functions](https://github.com/samayass/flask_portfolio/commit/b3366dbb9d8228090746ac992f8b7d90695f255b#:~:text=code%20from%20Shreya-,function%20changeImage()%20%7B,%7D,-//Random%20Motivational%20Quote), Procedural Abstraction
  * Sequence - the computer runs the code in order, from the top to the bottom, one line at a time
  * Procedure - a group of programming instructions that has a purpose (Procedure in JavaScript - function; Procedure in Python - def)
  * Procedural Abstraction - allows procedure to be used without needing to know the details of how it works (the name tells you what the procedure does and you can just use it by naming the procedure) 
* [OOP](https://github.com/samayass/flask_portfolio/blob/403e7dd4e39b8fee75f6f3aadb61474bc8a35ce4/palindrome.py#L4-L16), Class, Attribute, Method, Object 
  * OOP or object-oriented programming is a computer programming model that focuses mostly on objects and classes
  * Class is a template that helps create objects, define variables, and defines methods for all the objects in a type ```<div class="container" id="todo-list">```
  * Attributes are a characteristic, they are essentially data stored in a class that represent the state of the class ```<img src="/static/assets/SAwithmask.jpg"/>```
  * Methods are programmed procedures that are part of a class and in all the class' objects, can be re-used multiple times
  * Objects are units of code, they are made into a class and usually defined to be shared and used (to do whatever they're defined to do)
* [CRUD](https://github.com/samayass/flask_portfolio/blob/main/templates/crudtable.html)
  * Create, Read, Update, Delete
  * Major operations of a database, and essential to the creation of a successful one
* Sort, Search-Linear/Binary
  * Sort - rearrange/organize items/data into a certain order (easier to read, more efficient, easier to implement search algorithm)
    * (unsorted) 3 1 4 2 --> 1 2 3 4 (sorted)
  * Linear Search (or sequential search) - searching one by one (sequentially) until you find the item (not as efficient as binary search)
  * Binary Search - split the whole sorted list of items into two halves/from the middle, you can check if it matches and if it doesn't, then whether the item is before or after this middle item, then you can eliminate half of the items and repeat the process until you find the item.
  * ![pic](https://camo.githubusercontent.com/35ff5bac08a8c9a7726c60b66c8bfcfd843fc325d3fd96df2211c6c21ef873b8/68747470733a2f2f69322e77702e636f6d2f616c676f726974686d732e7475746f7269616c686f72697a6f6e2e636f6d2f66696c65732f323031392f30382f4c696e6561722d5365617263682d56532d42696e6172792d5365617263682e706e673f726573697a653d3534382532433436322673736c3d31)