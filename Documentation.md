> JsDoc will replace this page in the future

### All function

Function | Parameters | Description
---- | ---- | ----
q | selector | Query
qi | id | Query by Id
qa | selector | Query All
qs | element, selector | Query in Sub element
qas | element, selector | Query All in Sub element
ff | list, function(i) | For each call Function
qaff | selector, function(i) | Query All For each call Function
qasff | element, selector, function(i) | Query All in Sub element For each call Function
fif | max, function(i) | For each Integer from 0 call Function
r | method, link, params, callback(text, code), callback_error(text, code) | Request 
rp | link, params, callback(text, code), callback_error(text, code) | Request Post
rg | link, params, callback(text, code), callback_error(text, code) | Request Get
rgr | link, callback(text, code), callback_error(text, code) | Request Get Raw link
cloneTemplate | id | Clones the content of a `<template>` tag
elementFromHtml | html | Creates an element from a string
onEnter | element, function() | Calls the functions when the Enter key is pressed
onScrollNearEnd | limit, function() | Calls the functions when there are less than `limit` pixel left to scroll
