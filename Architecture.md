# Architecture

## Goal

Visualisation of social network dynamics with aid of D3.js library based on Sankey Diagrams plugin (http://bost.ocks.org/mike/sankey/).

## Problem decomposition

- loading data from file/url
- converting data to format that is understandable by D3.js
- visualising flow on sankey diagrams


## Functional requirements

- loading data in most commmon file format for social network dynamics and converting it to json format that is easily understandable for sankey diagrams plugin
- for small networks:
 - visualising entire ensemble of groups at selected range of time
- for large networks:
 - selecting single group at given time point and showing all groups that contributed to its count and all groups that it has contributed to
- for short timescales:
 - for selected groups showing entire timescale
- for long timescales:
 - showing only a portion of entire timescale (selected on a range slider)
- on visualisation:
 - clicking on bars representing group time snapshot allows for viewing individuals in group along with their age in the group (do groups persist in time?) on a separate visualisation
 - clicking on edges representing flow allows for viewing individuals transferred
 - edge width is proportional to count of individuals transferred on a separate visualisation
 - clicking on individual allows for viewing all groups he was participant of on sankey diagram


# Technology stack

- ASP.NET MVC 5
- D3.js
- Cytoscape.js
- TypeScript
- Aurelia for page skeleton
- Bootstrap for UI
- possibly other js ui libraries added as they are needed

# Similar projects

A lot of popular environments (Gephi, Cytoscape) for analyzing graph data have some support for analyzing network group dynamics. Mostly they present snapshot of a graph at given timestamp with nodes belonging to the same group coloured using the same colour. 

Sankey Diagram is an aggregated approach to this issue and it should yield a better visualisation or networks that aggregate well (relatively few groups at each timestamp) and exchange individuals in large batches (minimizing edge number between groups). Of course that assumption won't hold for all networks and so contraints on edge cases are added in functional requirements.

# Questions

- what is common format for expressing network dynamics?
- ask for sample files
- what should be added and/or changed in functional requirements?
- what for next meeting?
