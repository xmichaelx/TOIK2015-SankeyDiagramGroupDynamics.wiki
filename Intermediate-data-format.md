After computing graph dynamic properties, they are stored in an intermediate json format and available for download (through **Export** button). 

Format is in the following format:


    [
       {
          "start" : <time id>, 
          "end" : <time id, should be greater than start>
          // start and end determine between which two time periods there following data will be computed
          "cont" : { { "prev": <community_id>, "next": <community_id>}, (...), { "prev": <community_id>, "next": <community_id>}},
          "split" : {{ "prev": <community_id>, "next": <community_id>}, (...), { "prev": <community_id>, "next": <community_id>}},
          "merge" : {{ "prev": <community_id>, "next": <community_id>}, (...), { "prev": <community_id>, "next": <community_id>}}
          

       }
    ]