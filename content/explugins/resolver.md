+++
title = "resolver"
description = "*resolver* - perform recursive DNS resolving using resolver-lib."
weight = 10
tags = [  "plugin" , "resolver" ]
categories = [ "plugin", "external" ]
date = "2026-12-01T11:44:00+11:00"
repo = "https://github.com/mr-torgue/resolver"
home = "https://github.com/mr-torgue/resolver/blob/master/README.md"
+++

## Description

The resolver plugin implements a DNSSEC-validating recursive resolver based on the [resolver-lib](https://github.com/mr-torgue/resolver-lib) library.
Unlike, the `unbound` plugin, it does not rely on CGO, since it is written completely in go.
It also supports communication between resolver and nameserver using DoQ or DoT (although full compatibility with [RFC 9539](https://www.rfc-editor.org/rfc/rfc9539.html#name-introduction) is a work in progress).
The plugin has a TLS cache so that advanced features such as 0-RTT for DoQ can be used.
Experimental post-quantum cryptography(PQC) support can be enabled by replacing the underlying DNS library using `replace github.com/miekg/dns => github.com/mr-torgue/dns v1.2.1`. 
Note, this requires OpenSSL 3.x, oqs-provider, and CGO. Only enable this if you really need PQC support.

To enable this plugin, it is recommended to place `resolver:github.com/mr-torgue/resolver` in `plugin.cfg` (coredns) just above the `file` plugin.

## Syntax
The `resolver` block has the following syntax.
~~~ txt
resolver {
	timeout [TimeString] (default "1s")
	hints [Filename]     (default "named.root")
	anchor [Filename]    (default "root-anchors.xml")
	udpsize: [Uint]      (default 1232)
  	dnsport: [Uint]      (default 53)
  	doqport: [Uint]      (default 853)
	dotport: [Uint]      (default 8853)
  	clientType [String]  (default "udp")
	nofallback          
	nodnssec            
	notlsverify          
	nocache     
	notlscache         
	nopqcmode            
	log 
}
~~~
Changing `timeout` is **not recommended**, the default timeouts are quite accurate and the current setting sets the timeout for all clients.
With `hints` and `anchor` you can set custom root servers, which is generally **not recommended**.
With `clientType`, you can indicate the resolver's preferred client (doq, dot, udp, or tcp).
By default the resolver falls back to the udp or tcp client if dot or doq don't work. This fallback mechanism can be disabled with `nofallback`.
At the moment, the resolver keeps track of failed connections over doq or dot, so that it does not keep trying.
DNSSEC can be disabled with `nodnssec`.
TLS verification can be disabled with `notlsverify`.
The TLS cache and DNS cache can be disabled with `notlscache` and `nocache`, respectively.
By default resolver uses PQC algorithms for TLS, this can be disabled with `nopqcmode`.

## Metrics

If monitoring is enabled (via the *prometheus* directive) the following metric is exported:

* `coredns_resolver_request_count_total{server}` - query count to the *resolver* plugin.

The `server` label indicated which server handled the request, see the *metrics* plugin for details.


## Examples

A resolver that queries over UDP with TCP fallback.
``` corefile
resolver {
  clientType "udp"
  log 
}
```

A resolver that queries over UDP without TCP fallback.
``` corefile
resolver {
  clientType "udp"
  nofallback
  log 
}
```

A resolver that queries over DoQ with fallback
``` corefile
resolver {
  clientType "doq"
  notlsverify 
  log
}
```
## To Do

The resolver and resolver library have been tested, but use for production environments is still experimental.
There are several items that have to be addressed:
1. Full conformity to RFC 9539
2. Adding more metric

## Also See

See the github repositories for [resolver](https://github.com/mr-torgue/resolver) and [resolver-lib](https://github.com/mr-torgue/resolver-lib) for more information.
Visit our [website](hydra-dns.au) for more information on our research and experimentation on DNSSEC and post-quantum cryptography.
