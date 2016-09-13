curl -v -s http://localhost:8080/rest/randomquestion

Who is the president of the USA (last name)?* timeout on name lookup is not supported
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/randomquestion HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.50.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 06:42:26 GMT
< Content-Type: text/plain
< Content-Length: 44
< Server: Jetty(9.3.11.v20160721)
<
{ [44 bytes data]
* Connection #0 to host localhost left intact



curl -v -s http://localhost:8080/rest/testanswer?question=What%20is%20the%20co                                                                                                                                                                                               lor%20of%20the%20sky?&answer=b

[1] 8388
false* timeout on name lookup is not supported
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=What%20is%20the%20color%20of%20the%20sky? HTTP/1                                                                                                                                                                                               .1
> Host: localhost:8080
> User-Agent: curl/7.50.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 06:41:47 GMT
< Content-Type: text/plain
< Content-Length: 5
< Server: Jetty(9.3.11.v20160721)
<
{ [5 bytes data]
* Connection #0 to host localhost left intact
[1]+  Done                    curl -v -s http://localhost:8080/rest/testanswer?q                                                                                                                                                                                               uestion=What%20is%20the%20color%20of%20the%20sky?
