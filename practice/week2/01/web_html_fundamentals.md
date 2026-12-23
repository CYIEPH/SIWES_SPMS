
# Week 2 - Day 1: Web and HTML Fundamentals

## 1. Introduction

A web application is a software application that users
access through a web browser.

Our Student Profile Management System (SPMS) will be
developed as a web-based application.

Before developing the application, we must understand
how the web works and how web pages are constructed.

## 2. Learning Objectives

By the end of this lesson, learners should be able to:

1. Explain how the web works.
2. Distinguish between a client and a server.
3. Explain HTTP and HTTPS.
4. Identify the components of a URL.
5. Explain the purpose of localhost.
6. Understand the structure of an HTML document.
7. Distinguish HTML tags, elements and attributes.
8. Use semantic HTML elements.
9. Create and test a basic HTML page.
10. Inspect a webpage using browser developer tools.

## 3. The Internet and the Web

The Internet is a global network of interconnected
computer networks.

The World Wide Web is a system of interconnected
resources that can be accessed through the Internet
or other networks using web technologies.

The Internet provides the network infrastructure,
while the Web provides a way to access resources
through browsers and web servers.

The Internet and the Web are related but are not
exactly the same thing.

## 4. Client-Server Architecture

Most web applications operate using a client-server
architecture.

### 4.1 Client

A client is a program that requests resources or
services from another program.

In web development, the browser normally acts as
the client.

Examples of web browsers include:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

### 4.2 Server

A server is a program or computer that provides
resources or services to clients.

In our development environment, xampp Apache acts as
the web server.

Apache receives HTTP requests and returns appropriate
HTTP responses.

### 4.3 Request and Response

A request is a message sent by a client asking
a server to perform an operation or provide a resource.

A response is the message returned by the server.

The response may contain:

- HTML documents.
- CSS stylesheets.
- JavaScript files.
- Images.
- JSON data.
- Error messages.

The basic communication process is:

Browser
   |
   | HTTP Request
   v
Apache Web Server
   |
   | Locates or processes the requested resource
   |
   | HTTP Response
   v
Browser displays the result

## 5. HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol.

It defines how requests and responses are exchanged
between web clients and servers.

HTTPS is HTTP protected using TLS encryption.

HTTPS helps protect the confidentiality and integrity
of information transmitted between the client and
server and supports server authentication.

Our default local XAMPP environment uses HTTP for
this practical exercise.

A production application handling student credentials
and personal information should use HTTPS.

## 6. Understanding URLs

URL stands for Uniform Resource Locator.

A URL identifies the location of a resource and
provides information about how to access it.

Consider the following URL:

http://localhost/SIWES_SPMS/practice/Week2/01/index.html

Its components include:

### Scheme

http

Specifies the communication protocol.

### Host

localhost

Identifies the local computer as the destination.

### Port

HTTP normally uses port 80 when no port is explicitly
specified.

HTTPS normally uses port 443.

### Path

/SIWES_SPMS/practice/Week%202/Day%201/index.html

Identifies the requested resource on the server.

The characters %20 represent spaces in a URL
(if there is any; notice our original linkh has none, but take note).

## 7. Understanding Localhost

Localhost is a hostname that refers to the computer
on which the requesting program is running.

It commonly resolves to a loopback IP address:

- IPv4: 127.0.0.1
- IPv6: ::1

When we visit localhost, we are communicating with
a service running on our own computer.

An Internet connection is not required to access
a properly configured local web server.

## 8. XAMPP and the Document Root

XAMPP provides a local web development environment.

The default Apache document root in our Windows
installation is:

C:\xampp\htdocs

Files placed inside this directory can normally
be requested through Apache, subject to its
configuration and access restrictions.

Our project is located at:

C:\xampp\htdocs\SIWES_SPMS

Therefore, its base local URL is:

http://localhost/SIWES_SPMS/

Apache maps incoming URL paths to appropriate
resources according to its configuration.

## 9. What Is HTML?

HTML stands for HyperText Markup Language.

HTML is a markup language used to describe the
structure and meaning of webpage content.

HTML is not a general-purpose programming language.

It describes content using elements such as:

- Headings.
- Paragraphs.
- Links.
- Images.
- Lists.
- Tables.
- Forms.
- Sections.

## 10. HTML, CSS and JavaScript

These three technologies have different responsibilities.

### HTML

Defines the structure and meaning of webpage content.

### CSS

Controls the visual presentation of webpage content.

Examples include colours, spacing, fonts and layouts.

### JavaScript

Provides programmable behaviour and interactivity.

Examples include responding to button clicks,
validating input and dynamically updating content.

During today's practical, we will use HTML only.

## 11. HTML Tags, Elements and Attributes

### 11.1 Tags

Tags are markup syntax used to define HTML elements.

Example opening tag:

<h1>

Example closing tag:

</h1>

The forward slash identifies the closing tag.

### 11.2 Elements

An HTML element represents a part of a document.

Example:

<h1>Student Profile Management System</h1>

This element consists of:

- Opening tag.
- Text content.
- Closing tag.

Some elements, such as img, meta and br, are void
elements and do not have closing tags.

### 11.3 Attributes

Attributes provide additional information or
configuration for HTML elements.

Example:

<a href="#about">About</a>

In this example:

- a is the element name.
- href is the attribute name.
- #about is the attribute value.
- About is the visible link text.

## 12. Basic HTML Document Structure

A modern HTML document normally contains:

- DOCTYPE declaration.
- html element.
- head element.
- body element.

### DOCTYPE

<!DOCTYPE html>

Tells the browser to render the document using
modern standards mode.

### html

The root element of the HTML document.

### head

Contains document metadata and resource references.

Examples include:

- Page title.
- Character encoding.
- Viewport configuration.
- Stylesheet references.

### body

Contains the main document content presented
to the user.

## 13. Semantic HTML

Semantic HTML uses elements that describe the
meaning and responsibility of their content.

Common semantic elements include:

| Element | Responsibility |
|---------|----------------|
| header | Introductory content |
| nav | Navigation links |
| main | Primary page content |
| section | Thematically related content |
| article | Self-contained content |
| aside | Indirectly related content |
| footer | Footer information |

Semantic HTML improves:

- Document organization.
- Accessibility.
- Maintainability.
- Machine understanding of content.

A div element is a generic container without
specific semantic meaning.

## 14. HTML Comments

HTML comments are written using the following syntax:

<!-- This is an HTML comment. --> : shortcut = ctrl+/

Comments help developers understand source code.

They are not displayed as normal webpage content.

However, users can inspect HTML comments through
the page source or browser developer tools.

Therefore, never place passwords, private keys
or sensitive information inside HTML comments.

## 15. How a Browser Displays an HTML Page

When a user opens our practical page:

1. The browser interprets the URL.
2. The browser connects to the local Apache server.
3. The browser sends an HTTP request.
4. Apache locates the requested HTML file.
5. Apache returns an HTTP response.
6. The browser parses the HTML document.
7. The browser constructs the Document Object Model.
8. The browser calculates the layout.
9. The browser renders the page.

The Document Object Model (DOM) represents the
document as a tree of objects.

JavaScript can later interact with this tree.

## 16. HTTP Status Codes

HTTP responses contain status codes that describe
the result of a request.

| Code | Meaning |
|------|---------|
| 200 | OK |
| 301 | Moved Permanently |
| 400 | Bad Request |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

A successful request for our HTML file will
normally return status code 200.

## 17. Practical Exercise

Create an HTML file named index.html in:

practice/Week 2/Day 1/

The page will represent a basic landing page for
the Student Profile Management System.

It must contain:

1. A valid HTML document structure.
2. Document metadata.
3. A header.
4. Navigation links.
5. Main content.
6. An introduction section.
7. A features section.
8. An about section.
9. A footer.
10. Explanatory HTML comments.

No CSS or JavaScript is required today.

## 18. Testing the Practical

1. Open XAMPP Control Panel.
2. Start Apache.
3. Save index.html.
4. Open a web browser.
5. Visit:

http://localhost/SIWES_SPMS/practice/Week%202/Day%201/

6. Test the navigation links.
7. Right-click the page and select Inspect.
8. Examine the HTML elements.
9. Open the Network tab.
10. Reload the page.
11. Inspect the HTTP request and response.

## 19. Additional Practical Tasks

After understanding the original code:

1. Change the document title.
2. Add another feature to the features list.
3. Add a new section with a unique id.
4. Create a navigation link to that section.
5. Observe what happens when a navigation link
   references an id that does not exist.
6. Inspect the DOM using browser developer tools.
7. Validate the HTML using the W3C HTML validator
   when an Internet connection is available.

## 20. Knowledge Check

1. What is the difference between the Internet
   and the World Wide Web?

2. What is a client?

3. What is a web server?

4. What is the responsibility of Apache?

5. What is the difference between HTTP and HTTPS?

6. What does localhost represent?

7. What is the purpose of htdocs?

8. What is HTML?

9. What is the difference between an HTML tag,
   element and attribute?

10. What is semantic HTML?

11. What is the difference between head and header?

12. What is the Document Object Model?

13. What does HTTP status code 404 mean?

14. What are the respective responsibilities of
    HTML, CSS and JavaScript?

15. Can users inspect HTML comments?

## 21. Expected Learning Outcomes

After completing this practical, we should
understand how a browser communicates with a web
server and how HTML defines webpage structure.

We should also be able to create, inspect,
modify and locally serve a semantic HTML document.

The next practical will introduce HTML forms
and accessible input controls.

**End of Week 2 - Day 1.**
