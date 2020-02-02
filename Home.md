# Welcome to the rebol-httpd wiki!

## Simple Example

```
Rebol [
    title: "Demo Usage"
    Notes: {
        check the request/action. If it matches a request of the web root, then deliver the index.html
        If you want to add cookies etc, then you'll have to currently modify the build-header function
        in the httpd.

        Currently you can use `render` to send text to the client.  This sets the http code to 200.
        But it would be good if we had options to also set header values
        eg.  set-cookie, and CORS.
    }
]

import <httpd>

srv: open [
    scheme: 'httpd 8888 
    [
        probe request/action
        if request/action = "GET /" [
            response/content: read %index.html
            ; response/length: length-of response/content ;; done in build-header
        ]
        probe response
    ]
] 
    
wait [srv]
```

What's happening here is that the action block 

```
    [
        probe request/action
        if request/action = "GET /" [
            response/content: read %index.html
            response/length: length-of response/content
        ]
        probe response
    ]

```

is copied to the port/spec/ref field untouched, and can be expanded on using the `INIT` function.

The `dispatch` function in the scheme is called [here](https://github.com/metaeducation/rebol-httpd/blob/master/httpd.reb#L78) when the code processing a `read` event concludes that all the data has arrived.  