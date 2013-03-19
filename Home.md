* [[Basic Usage]]
* [[Frequently Asked Questions]]
* [[When should I use Celluloid::IO?]]
* [[Using Celluloid::IO with existing Ruby libraries]]
* [[Libraries that support Celluloid::IO]]

## API

### Stream Sockets

* [Celluloid::IO::TCPSocket](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/TCPSocket): Duck type for Ruby's `TCPSocket`
* [Celluloid::IO::TCPServer](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/TCPServer): Duck type for Ruby's `TCPServer`
* [Celluloid::IO::UNIXSocket](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/UNIXSocket): Duck type for Ruby's `UNIXSocket`
* [Celluloid::IO::UNIXServer](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/UNIXServer): Duck type for Ruby's `UNIXServer`
* [Celluloid::IO::Stream](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/Stream): Base class of all stream sockets

### SSL Sockets

**NOTE**: SSLSockets are also `Celluloid::IO::Stream`-based sockets

* [Celluloid::IO::SSLSocket](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/SSLSocket): Duck type for Ruby's `OpenSSL::SSL::SSLSocket`
* [Celluloid::IO::SSLServer](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/SSLServer): Duck type for Ruby's `OpenSSL::SSL::SSLServer`

### Datagram Sockets

* [Celluloid::IO::UDPSocket](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/UDPSocket): Duck type for Ruby's `UDPSocket`

### DNS

* [Celluloid::IO::DNSResolver](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO/DNSResolver): Asynchronous DNS resolution support for Celluloid::IO