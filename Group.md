# Group

The group block helper lets you group a list of objects into a 'key-values' pairs based on a function that you pass in as a string.
> Note that group is a synchronous helper.

This page shows you how to use the helper. If you are interested in how and why I created it, you can read [my blog post]() about this helper.

## Required packages
N/A

## Parameters

The first, required parameter is the list object that you want to group. This parameter is not specified by name.

* by : _required_, _string_ This is the function that will be used to group the list of objects. It has to take a single parameter. At runtime, the parameter is an element of the list that you pass in as the first parameter, so be sure to use the parameter accordingly. __Also note that for know, you have to specify the whole function in one line.__

## How it works

The function that you pass in as the _by_ parameter is run for all elements in the list that you pass in as the first parameter. The result of this grouping is an array of keys (all the different outputs of the grouping function for every element in the list) and an object that has an array for every different key containing the elements that, if passed to the grouping function, produce the given output.
Inside the helper you can use the _key_ property to output the key and the _items_ property to access the elements that belong the _key_.

## Example
The following example shows how to group posts by their publication month. The _group_ helper is used inside the _get_ helper that downloads the posts. This list is passed to the _group_ helper and a function that returns the publication month in a nicely formatted way is passed to the _by_ parameter. The items are then iterated over with the _each_ helper.

```
{{#get 'posts' limit='all'}}
  {{#group posts by='function (item) {  var monthNames = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"]; return monthNames[(new Date(item.published_at).getMonth())]+" "+(new Date(item.published_at)).getFullYear(); } '}}        
    <b>{{ key }} </b>
    <br>
    {{#each items}}
      <span>
        {{#if featured}}
          <span class='fa fa-star'></span>
        {{/if}}
        {{date published_at format="MMM DD, YYYY"}}:&nbsp;  
        <a href="{{url}}">{{title}} </a>
      </span>
      <br>
     {{/each}}                       
  {{/group}}
{{/get}}            
```


## Credits

The code of this helper is based on https://www.npmjs.com/package/handlebars-group-by . This helper only allows for specifying a simply property as the grouping key, which might not be enough for complicated scenarios like the one presented before.