# Introduction-to-HTML5
Understanding HTML

HTML stands for Hypertext Markup Language, which uses tags to annotate documents for web browsers.
HTML files are recognized by browsers (e.g., Chrome, Firefox) and can be read to display content on screens.
Evolution of HTML

HTML was created in 1990 to connect documents via hyperlinks, primarily for scientific research.
The introduction of graphical browsers like Mosaic in 1993 led to debates about incorporating images and layout, shifting the focus from pure content.
HTML5 and Its Guidelines

HTML5 emerged as a collaboration between W3C and the Web Hypertext Application Technology Working Group, establishing guidelines for new features.
Key principles include reducing reliance on external plug-ins, replacing scripting with markup, and ensuring device independence for accessibility.

The magic pages 
Client-Server Relationship

Clients are personal devices (like laptops and phones) that request resources from servers.
Servers store resources and respond to client requests, often using networks like LAN (Local Area Network) or WAN (Wide Area Network).
Understanding URLs

A URL consists of three parts: the protocol (e.g., HTTP, HTTPS), the domain (e.g., google.com), and optionally, a document.
Protocols determine how data is transferred, with HTTPS being secure for sensitive transactions.
Request-Response Cycle

When a URL is entered, multiple files are requested, not just a single web page.
The server returns various files, including headers and cookies, and may send error codes if the request cannot be fulfilled.

Looking at the browser for options
Browser Overview

Different browsers have unique features, advantages, and disadvantages.
Popular browsers include Internet Explorer, Microsoft Edge, Google Chrome, and Firefox, each with varying levels of market share and user preference.
Browser Compatibility

It's essential for web developers to test websites across multiple browsers to ensure compatibility.
Browsers like Google Chrome focus on security, while Firefox is open-source, allowing community contributions.
Accessibility and Standards

Accessibility refers to how well browsers support HTML5 and assistive technologies.
Newer browsers like Microsoft Edge have better compliance with accessibility standards compared to older ones like Internet Explorer.

How to use an editor to create an HTML file 
Organizing Your Files

Create a dedicated folder for your HTML files to keep them organized (e.g., "HTML Week 1").
Use a consistent naming convention for your files, avoiding spaces and opting for formats like camelCase or dashes.
Choosing an Editor

Recommended editors include Notepad++, Sublime, and Visual Studio Code for Windows, and TextWrangler or VS Code for Mac.
Save your file immediately after creating it and ensure it is saved in the correct folder.
Creating Your First HTML Page

Start with the basic structure: include the DOCTYPE, head section, and body content.
Save your work frequently and refresh your browser to view changes after editing your HTML code.
Common Issues and Solutions

If your HTML file opens in an editor instead of a browser, use "Open With" to select a browser.
Ensure your file has the correct .html extension and refresh the browser to see updates after making changes.

How to use VS Code
Getting Started with Visual Studio Code

Open Visual Studio Code and navigate to your project folder to access all related files.
Create a new text file named "firstPage.html" and start coding with essential HTML tags.
Editing and Saving Your Work

Use the built-in features of Visual Studio Code to assist with coding, such as auto-completion for tags.
Save your work frequently and check how it appears in a web browser by reloading the page.
Using Live Server for Real-Time Updates

Install the "Live Server" extension to see changes in real-time as you code.
This tool allows for a more efficient workflow by automatically refreshing the browser when changes are saved.
Overall, the content emphasizes the importance of proper file management and coding practices while using Visual Studio Code for web development.

Module 2
The Document Object Model(DOM)
Understanding the DOM

The DOM represents HTML as a tree structure, with the HTML tag as the root.
A well-formed HTML document consists of three parts: Doctype, head, and body.
Components of a Well-Formed Document

The Doctype specifies the HTML version, with HTML5 using a simple declaration: <!DOCTYPE html>.
The head contains metadata, such as the page title and language, while the body holds the displayable content.
Validating HTML Code

It's essential to validate your HTML code to ensure it is well-formed and adheres to standards.
Validators can identify errors in your code, and fixing one error may resolve multiple issues.

HTML Tags And Syntax
HTML Tags Overview

HTML tags consist of a start tag and a closing tag, with some tags being self-closing (e.g., image tag).
Common tags include headings (h1 to h6), paragraph tags, and div tags, each serving specific purposes in structuring content.
Attributes and Display Types

Tags can have attributes that provide additional information, such as source for images and alt text for accessibility.
Display types are categorized as block (e.g., headings, paragraphs) and inline (e.g., images), affecting how elements are rendered on the page.
Common HTML Practices

Proper use of tags and attributes is crucial for semantic meaning and accessibility, especially for screen readers.
Understanding the difference between tags and attributes, as well as using special entities for displaying characters, is essential for writing clean HTML code.

Semantic Tags 
Web Design Fundamentals

Emphasizes the significance of having a clear design plan before coding.
Introduces the concept of structuring a webpage with sections like header, footer, and main content.
Key HTML5 Semantic Tags

Header Tag: Used for grouping introductory content and navigation aids; it is a block tag that enhances accessibility for users with assistive devices.
Nav Tag: Contains links to other parts of the same webpage, aiding navigation without external links.
Footer Tag: Typically found at the bottom of the page, it includes copyright information and links to related documents.
Additional Semantic Tags

Figure Tag: Offers more semantic meaning than the image tag, allowing for captions and additional information related to images.
Other tags include structural elements like article and section, as well as input types for forms, enhancing user experienc

HyperLinks
Understanding Links

Links, or hyperlinks, connect different documents on the web, creating a network of related information.
The anchor tag (<a>) is used to create links, requiring a hyper reference (URL) and content (clickable text or image).
Types of Links

Absolute links contain a full URL, including the protocol (http/https), host, and document name.
Relative links refer to files within the same site, making it easier to manage when moving files.
Link Usability and Accessibility

Use informative names for links to enhance usability, especially for users relying on assistive technologies.
Images can also serve as links, but they should include alt text for accessibility.

Useful Tags 
Block Tags

Common block tags include <p> for paragraphs and <div> for grouping content, but they are generic.
Semantic tags like <header>, <nav>, <footer>, and <figure> provide more meaningful structure to web pages.
Inline Tags

Inline tags such as <span>, <cite>, <abbr>, <time>, <code>, <sub>, and <sup> allow for styling text without breaking the flow of content.
The <abbr> tag, for example, provides expanded definitions on hover, enhancing accessibility.
Special Tags Needing More

Tags like <button>, <meter>, <progress>, <iframe>, and <map> often require JavaScript for full functionality.
The <iframe> tag allows for embedding content from other sources, while <meter> and <progress> visually represent values but need JavaScript for updates.
