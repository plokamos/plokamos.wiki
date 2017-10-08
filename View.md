A View object is a made up of a Mustache.js template which adheres to the Plokamos specification on class and attribute naming as well as a set of event handlers to process user interactions.

The template describes the user interface based on a parameter in the form of a JSON object which describes annotations like the following:

How this information is rendered into a interface is up to the designer of a Plugin. The only requirement for the Plugin to work is that the annotation data is stored into HTML5 data-attributes according to the Plokamos specification:

.graph.old .triple.updated .object-original .object .graph.old .triple .graph.new .object

This allows for generic parsing of user interfaces with very different appearances, e.g. a single parser can interpret a Bootstrap form, a d3.js visualization or an embedded AngularJS app.
