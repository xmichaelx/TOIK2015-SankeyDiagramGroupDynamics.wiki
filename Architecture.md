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
 - clicking on bars representing group time snapshot allows for viewing individuals in group along with their age in the group (do groups persist in time?)
 - clicking on edges representing flow allows for viewing individuals transferred
 - edge width is proportional to count of individuals transferred
