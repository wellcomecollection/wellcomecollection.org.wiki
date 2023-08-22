
Date | Work
--- | ---
20/02/2023 | Global search live
20/02/2023 | bug in images global search. flicks back to images before going to search/images
11/10/2022 | Double counting of catalogue item views fixed
13/11/2021 | 13/11/2021-22/11/2021 Segment not tracking search. Can only impute numbers
11/11/2021 | 11/11/2021-21/11/2021 no data while conversion* index changed to conversion-metrics-prod.
17/05/2021 | Item view definition: (page.name:item or page.name:image) and (page.query.canvas.number:1 or NOT page.query.canvas.number:*) and NOT (source:viewer/paginator). Stats start being produced from Kibana visualisation
21/01/2021 | Item view duplicate problem fixed. 
07/12/2020 | Item view definition in conversion* index: (page.name:item or page.name:image) and (page.query.canvas.number:1 or NOT page.query.canvas.number:*) and NOT (source:viewer/paginator). From 7 December, stats produced by downloaded reports deduped by page.query.workId = workId to produce stats on unique items viewed. Replaces use of GA workDetails event category to identify unique workIds 
05/12/2020 | Segment stops tracking for 5 days. images api not firing when user clicks on view
01/12/2020 | Kibana index conversion* created to replace search_relevance_implicit
01/12/2020 | search definition: (page.name:images or page.name:works) and page.query.query:\ and properties.totalResults:\ and (page.query.page:1 OR NOT page.query.page:*)
01/12/2020 | works page view definition: page.name:work and page.query.id:*
13/10/2020 | filters introduced. topic buttons removed, whole API available, images API created
29/10/2019 | date filters deployed
29/10/2019 | New index search_relevance_implicit. Created when bug in tracking_search index identified: does not pick up first search. 
















































