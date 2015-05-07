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
- for short timescales
 - for selected groups showing entire timescale
