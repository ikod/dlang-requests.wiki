Welcome to the dlang-requests wiki!
### Make a Request ###
Making request with dlang-requests is very simple. First of all install and import *requests* module:

    import requests;
Now, if everything we need, is content of some webpage we can just receive it:

    auto content = getContent("http://httpbin.org/");
*getContent* fetch complete document to buffer and return it to the caller. *content* can be converted to string, or can be used as range. For example, if you need to count lines in *content*, you can directly apply *splitter* and *count*:

    writeln(content.splitter('\n').count);
or count non-empty lines:

    writeln(content.splitter('\n').filter!"a!=``".count);

 Actually buffer is *ForwardRange* with *length* and *random access*, so you can apply many algorithms directly to it. Or you can extract data in form of ubyte[], using method data:
 

    ubyte[] data = content.data;



Here is link to submodules docs: 
* [package](http://htmlpreview.github.com/?https://github.com/ikod/dlang-requests/blob/master/docs/package.html) - simplest interface (both http and ftp requests)
* [http](http://htmlpreview.github.com/?https://github.com/ikod/dlang-requests/blob/master/docs/http.html)
* [streams](http://htmlpreview.github.com/?https://github.com/ikod/dlang-requests/blob/master/docs/streams.html)