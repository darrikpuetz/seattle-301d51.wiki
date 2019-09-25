# Update/Delete

In a lecture yesterday and in this reading, we learned how to alter the data we are entering within the website. Whether it was by injecting it from tables or using API's to display new information, it is great to see how we could keep our sites relevant.

The <form> element defines how the data will be sent. All of its attributes are designed to let you configure the request to be sent when a user hits a submit button. The two most important attributes are action and method.

![](https://developer.mozilla.org/files/4291/client-server.png)

## The method attribute

This attribute defines how data is sent. The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common of which are the GET method and the POST method.

## The GET method

The GET method is the method used by the browser to ask the server to send back a given resource: "Hey server, I want to get this resource." In this case, the browser sends an empty body. Because the body is empty, if a form is sent using this method the data sent to the server is appended to the URL.

When the form is submitted using the POST method, you get no data appended to the URL, and the HTTP request looks like so, with the data included in the request body instead:

`POST / HTTP/2.0`
`Host: example.com`
`Content-Type: application/x-www-form-urlencoded`
`Content-Length: 13`

`say=Hi&to=Mom`


## Common security concerns

XSS and CSRF
SQL injection
HTTP header injection and email injection

