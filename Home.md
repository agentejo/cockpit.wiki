Welcome to the cockpit wiki!

## Roadmap

- related collection items
- auto updater 
- duplicate items action in list view
- file picker: delete / create folders
- mediamanager: copy / paste / move files functionality 
- default upload folder to allow just drag'n drop files into browser window (gallery)
- events overview page
- module / add-ons manager | installer

## JS API Example Queries

Here's a few more examples of using the JS API.

```
  $(document).ready(function() {
                    // {'sort':{'modified':-1}}
                    // {filter:{modified:1402394311}}
                    // {filter:{FileUpload1: "site:myDocument.pdf"}}
                    // {filter:{Title: {$regex: 'Word'}}} // Case Sensitive!
                    // {filter:{Tags: {$has: 'consumer'}}})
                    // {filter:{Tags: {$all: ['consumer','visual']}}})
                    
                    Cockpit.request('/collections/get/Promotions', {filter:{Tags: {$all: ['consumer','visual']}}}).success(function(items) {
                          if (items) {
                              for (i in items) {
                                  item = items[i];
                                  var d = $('<div class="panel"></div>');
                                  d.append('<h2>' + item.Title + '</h2>');
                                  d.append('<em>' + item.Subtitle + '</em>');
                                  d.append('<p><a href="anotherpage.html?item='+item._id+'">' + item._id + '</a></p>');
                                  $('#js2').append(d);
                              }
                          }
                      });
                  }); // ready
```