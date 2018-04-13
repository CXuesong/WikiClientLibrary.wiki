Listed are some problems you might occur during the journey of development. If you found anything else that could expand this list, feel free to [open an issue](https://github.com/CXuesong/WikiClientLibrary/issues), or [leave me a message on gitter](https://gitter.im/CXuesong/WikiClientLibrary?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)!

### I'm working with a private wiki, and I cannot login to it.
See [[ [MediaWiki] Advanced usages#private-wikis ]].

### Unexpected character encountered while parsing value: <.
Basically this is because WCL receives HTML when it expects JSON response. If it's the first time you come across this exception, please check whether you have used the correct MW API endpoint URL. Note that if the URL provided causes HTTP 301 redirects, client library will usually fail to forward the request to the redirect target (POST request will be converted to GET request, and request body is lost). As for more information, see [#38](https://github.com/CXuesong/WikiClientLibrary/issues/38).
