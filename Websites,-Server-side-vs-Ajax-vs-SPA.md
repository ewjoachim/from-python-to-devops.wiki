## Theory

Now you should have a good idea of what a classical server-side website is:
- 2 kinds of interactions:
	- Click on a link > GET > Server sends whole HTML page, browser parses it, replace the current page with this new page, loads resources (probably cached using Etag)
	- Validate a form > POST with data > Server usually sends a 302 > GET > Same as above

In some cases, this can be grossly inneficient.

- Interrogate on how we could do this better
- Separating the data from the format, the idea of an API
- Calling an API from within the browser
- Letting client code (a.k.a javascript) fetch and then format the data, and modify the DOM)
- Example: autocompletion
- Taking this a step further: controlling the whole page from templates and apis: Single-page applications
- A hybrid approach: isomorphic web apps

## Experiment

We'll experiment with SPAs on the Javascript module.