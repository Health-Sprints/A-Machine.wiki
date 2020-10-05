## Looking for a template framework to replace Markdown with HTML on GitHub Pages website!

We are looking for a template framework that will render HTML files on GitHub Pages similar to how we do it now with Markdown. See current [Hugo](https://independent-sage.github.io/Should-Schools-Reopen/#/) Markdown example.

We want to swap out the use of Markdown files on GitHub Pages as it seems like an unnecessary to be converting from HTML or XHTML (unzipped EPUB)[that we get from Fidus Writer] to Markdown that then has to be processed by Jekyll or Hugo back into HTML for a website.

Many Jekyll and Hugo templates say they can render HTML files, but so far I have not found one that works - with the features we need like auto nav building.

We also find that Markdown conversions default back to part HTML when encountering tables or complex artifacts.

Here are example websites using Jekyll and a Hugo framework that we already use:

* Jekyll - https://akademie-oeffentliches-gesundheitswesen.github.io/SpDi/ 
* Hugo - https://independent-sage.github.io/Should-Schools-Reopen/#/ 

Here are example of HTML and XHTML (unzipped EPUB):

* HTML - https://github.com/akademie-oeffentliches-gesundheitswesen/GlobaleGesundheit/tree/master/source 
* XHTML uzipped EPUB - https://github.com/akademie-oeffentliches-gesundheitswesen/GlobaleGesundheit/tree/master/ebook/EPUB 

The features that we need for a replacement HTML rendering framework on GitHub pages are:

* Premade general style like Bootstrap or the like, or something like https://html5up.net/editorial 
* Header, footer
* Navigation menu on left that can build menu items from the headers from a set of HTML/XHTML files in a folder. 
  * Where we can set header depth to be rendered in the menu. 
  * Have top level header from each file be an expandable menu.
  * Allow headers to be marked not to display in navigation menu
* Automatically write in GitHub repo into header
* Have a JS index and search function
* Have a metadata header that we can author
* Allow special pages to be included that could sit on GitHub and to be authored on GitHub, for example a GDPR or Imprint page.
* Headers create anchor links and render as linkable
