#Overview
The Population Explorer is a simple javascript library that facilitates real-time exploration of data sets using a simple user interface. The tool was designed to empower researchers to explore their medical research data in real time. A simple example of the tool is shown below, and can be found [here](http://bl.ocks.org/jwildfire/raw/82b1fbf001c50c4edde4/). 

[![Example](https://github.com/RhoInc/PopulationExplorer/wiki/img/example.png)](http://bl.ocks.org/jwildfire/raw/82b1fbf001c50c4edde4/)

First, users choose a "Subpopulation" of interest (e.g. a particular study site) or use the default settings to look across the whole population. Next, they define characteristics of interest to generate real-time rates. Both the rates and subpopulations can be updated in real time. This simple tool allows for surprisingly complex queries and facilitates data exploration, data cleaning and hypothesis generation. See the Basic Explorer example for an example using real data. For technical details and an explanation of how to create a population explorer of your own, see the User Guide.

# How to Use
The Population Explorer can be used in modern browsers (IE9+, Chrome, Firefox, etc.) either via the global namespace:
```html
<!--include d3 first-->
<script type='text/javascript' src='populationExplorer.js'></script>
```

or with an AMD module loader like [Require.js](http://requirejs.org/):
```javascript
require.config({paths: {populationExplorer: "populationExplorer"}});

require(["populationExplorer"], function(populationExplorer) {
  // initialize the tool here
  populationExplorer.init(...)
});
```

# Making a Chart
Each instance of the population explorer is created with a call to [popExplore.init()](), a function that configures and renders tool:

```javascript	
//example code goes here
```
    
The first argument, <code>"body"</code>, tells the function where to draw the chart. This is a simple CSS selector, so it may reference a DOM element name (like in this example) or target and id or class attribute, like <code>".chart-wrapper"</code>.

The second argument, `data/raw_data.csv`, is a path to the raw data, saved as a comma delimited file.

The third argument is a JavaScript object that sets a number of options for the chart. All of the possible configuration options are described [here](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration). The config object in this example sets some basic options like what dataset fields should be mapped to the <code>x</code> and <code>y</code> axes, what type of <code>marks</code> should be drawn, how wide the chart can get (<code>max_width</code>), its <code>aspect</code> ratio, and where <code>gridlines</code> should be drawn.

Behold! The code above will produce a chart like this:

![Example](https://github.com/RhoInc/Webcharts/wiki/example.png)

To see the real thing and look more closely at the code, [check out this gist](http://bl.ocks.org/nbryant/aeaf8d734d7600ca3afa). 