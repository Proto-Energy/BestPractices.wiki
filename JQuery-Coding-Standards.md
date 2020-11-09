**jQuery Coding Practices and Standards**
* Always try to use a CDN to include jQuery on your page. CDN Benefits
_<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js">_
_</script>_
> **Advantages of Using CDN**
* CDN deliver content faster then regular hosting provider because their server are globally distributed.(data centers)
* Files may be pre-cached. (jQuery used everywhere-someone visiting our page have already visited another page having jQuery).
* Scalability (High Performance)
### * Do not load multiple jQuery version.
###  jQuery Variables.
Always cache your jQuery selector returned objects in variables for reuse.
### **_Good Practice:_**
> ##### var id = $("id");
> ##### id.css("color", "green");
> ##### id.attr("title", $("#id").text());
> ##### id.fadeOut();

### jQuery Ready Event
### Good.
> ##### (function($,window,document) {
> ##### //$,window,document are now locally scoped.
> ##### $(function() { //DOM is ready });
> ##### }(window.jQuery,window,document));
### jQuery Selectors
Use ID selector wherever possible because it used document.getElementById() method of JS.
### ID based selectors
> ##### jQuery("#instruction div.another").css("background-color","grey");  // used querySelectorAll() method of JS
> ##### jQuery("#instruction").find("div.another").css("background-color","grey"); // getElementById(). the getelementbytagnames(). fast.
### Give Selector a Context.
> ##### $('.another'); _// SLower Traverse Entire DOM._
> ##### $('.another', '#instruction'); _// Faster . Search for another class in element having id instruction._

>Don’t Descend Multiple IDs or nest when selecting an ID. ID selection only handled using document.getElementById
> ##### $('div#inner');_ //bad_
> ##### $('#outer #inner'); _// bad_
> ##### $('.outer-container #inner'); _// bad_
> ##### $('#inner'); _// good, only calls _
> ##### document.getElementById();
### Tomuch specifity is also bad 
> ##### var $var = jQuery('#instruction ul.list .another'); // slower ( 3 level to Traverse)
> ##### var $var1 = jQuery('#instruction .another'); //faster ( 2 level to Traverse)
>**Dont Act on Empty element.**
>BAD: This runs other functions(rather extra work) before it realizes       there's nothing in the selection
> ##### $("#nosuchthing").slideUp();
### Good
> ##### var $mySelection = $("#nosuchthing");
> ##### if ($mySelection.length) {
> #####      $mySelection.slideUp(); }
### Event
**Event Delegation: Attach same event to multiple element.
> ##### // BAD, you are attaching an event to all the links under the list.
> ##### $("#list a").on("click", myClickHandler);

### Good, 
> only one event handler is attached to the parent.
> ##### $("#list").on("click", "a", myClickHandler);

/* single event listner for parent that will fire for all the decendants matching selector */

> ##### var list = $("#longlist");
> ##### list.on("mouseenter", "li", function(){
> ##### $(this).text("Click me!");
> ##### });

> ##### list.on("click", "li", function() {
> ##### $(this).text("Why did you click me?!");
> ##### });

> DO NOT use anonymous functions to attach events.
> #####Anonymous functions are difficult to debug, maintain, test, or reuse.
> ##### $("#myLink").on("click", function(){...}); // BAD

### Good
> ##### function myLinkClickHandler(){...}
> ##### $("#myLink").on("click", myLinkClickHandler);
###Use Object literals for parameters.
// BAD, 3 calls to attr()
> ##### $myLink.attr("href", "#").attr("title", "my link").attr("rel", "external");

### Good, 
> ##### only 1 call to attr()
> ##### $myLink.attr({ href: "#", title: "my link",  rel: "external"});

[More JQuery Practice ](https://learn.jquery.com/performance/optimize-selectors/)
