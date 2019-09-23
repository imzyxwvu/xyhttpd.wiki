An **HTTP transaction** is _a resource invocation to be served_. HTTP transactions are started by HTTP/1.1 requests or HTTP2 stream creations, and generally one-to-one associated with an HTTP/1.1 request, or an HTTP2 multiplexed stream. All HTTP transcations should be filtered by a series of HTTP services, and the first suitable handler will catch the transaction.

HTTP transactions provides a convenient interface. To use the interface, you need handles to them. Handles to HTTP transactions can be found in the `void serve(http_trx &tx)` callback of HTTP services. If you want to directly handle HTTP transaction instead of using predefined services, you may simply override the `serve` method of `class http_service` or use `class lambda_service`. Lua and JavaScript applets will also be able to define HTTP services and serve HTTP transactions.

```c++
class example_service : public http_service {
    virtual void serve(http_trx &tx) {
        // tx is the transaction handle
    }
};
```

Interface
=========
This subset of service APIs simply allow you to do what you want and do not have to concern about HTTP details. You just need to know about which file to provide, which backend service to forward to, or which URI to redirect the user agent to, according to what `request` indicates. When necessary, you can also turn the transaction into a WebSocket (via `accept_websocket`), or a raw stream (via HTTP/1.1 upgrade).

```c++
bool header_sent() const;
http_request *request;
string *postdata;
    
void serve_file(string filename);
void forward_to(string hostname, int port);
void forward_to(ip_endpoint *ep);
void forward_to(fcgi_connection *conn);
void redirect_to(string dest);
void display_error(int code);
websocket *accept_websocket();
stream *upgrade();
```

If you want to directly mess with HTTP response headers or build the resource on the fly, there are also some APIs at a lower level.

```c++
shared_ptr<http_response> get_response(int code);
void write(const string &buf);
void finish();
```

Note: HTTP transactions handle details such as content encoding, transfer encoding and keep-alive internally. This means HTTP features like compression will kick in automatically. Even though, you still have control on it. The recommended way to do that is alter the request by removing headers indicating client UA's compatibility of the feature, for example, `accept-encoding`.

Implementation Note: In the current implementation, GZip compression will kick in at first, and then chunked transfer encoding will kick in if the resource size is greater than the buffer threshold. This design tries its best to cache the response in the resource buffer to release backend resource faster, but also permits streaming resource which is huge and not suitable to cache. GZip compression and chunked encoding can co-exist.

Internals
=========

Phases
------

HTTP transactions have three phases - Not Handled, Header Sent and Finished.

* *Not Handled* means the transaction can be handled by other HTTP services. If exceptions raise, messages can be shown in a 500 Internal Server Error response. If transaction is still in this phase when all services are tried, a 404 Not Found response is sent.
* *Header Sent* means headers are sent but transaction is not finished, for example, when the transfer mode is CHUNKED and `finish` is not called.
* *Finished* means transaction is successfully handled or upgraded. `finish`, `upgrade` and all methods using them internally are guranteed to result the transaction in this mode. 

HTTP/1.1 Transfer Mode Logic
----------------------------

HTTP/1.1 allows multiple requests per one keep-alive connection. It is necessary to be able to determine the length of each HTTP message. There are several methods to indicate the user agent message length defined in the HTTP RFC. Current implementation is trying to make best use of them. To figure out which method the transaction is using, there are some `transfer_mode`s defined - UNDECIDED, SIMPLE, CHUNKED, HEADONLY, and UPGRADE. The later four modes can be switched into from UNDECIDED.

* *UNDECIDED* indicates there is still not enough information to select a suitable transfer mode. Headers are guranteed to be not sent (able to change).
* *HEADONLY* is used by transactions only require a heeader. Responses with status code 204 and 304, or for HEAD requests fall into this category. Transfer to this mode occurs at construction time of the transaction (HEAD requests), or in the `finish` call (Status code 204 and 304).
* If the transaction is not a head-only one, *SIMPLE* is the next mode expected. If the entire resource can be cached, this will be the mode in use. There will be a Content-Length in headers, and cached resource will be sent in the `finish` call. Transfer to this mode occurs only in the `finish` call.
* If the entire resource can not be cached, transaction will fall into the *CHUNKED* method. In this mode, resource cache is disabled and backend service data is streamed to the client. This means the clients' processing capability and network speed starts to block the backend service. Transfer to this mode occurs in the `write` calls.
* *UPGRADE*: This mode indicates an upgraded connection (WebSocket or CONNECT proxy for example). When transaction is already in this mode, all operations should be avoided.

Note: When implementing backend services, pay attention to the threshold of resource cache. If the services are sensitive to concurrent invocations, avoid *CHUNKED* mode and you will benefit from the resource cache. If resource data size is greater than the threshold, slow clients have a bad impact on the whole system performance since resource is streamed and flow control is passed through.