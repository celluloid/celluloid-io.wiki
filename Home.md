* [[Basic Usage]]
* [[Frequently Asked Questions]]
* [[When should I use Celluloid::IO?]]
* [[Using Celluloid::IO with existing Ruby libraries]]

## API

* [Celluloid::IO](http://rubydoc.info/github/celluloid/celluloid-io/Celluloid/IO): Include this module in classes to promote them to IO-aware Celluloid actors

### Socket Types

* [[Celluloid::IO::TCPSocket]]: Duck type for Ruby's `TCPSocket`
* [[Celluloid::IO::TCPSocket]]: Duck type for Ruby's `TCPServer`
* [[Celluloid::IO::UNIXSocket]]: Duck type for Ruby's `UNIXSocket`
* [[Celluloid::IO::UNIXSocket]]: Duck type for Ruby's `UNIXServer`
* [[Celluloid::IO::UDPSocket]]: Duck type for Ruby's `UDPSocket`

### SSL

* [[Celluloid::IO::SSLSocket]]: Duck type for Ruby's `OpenSSL::SSL::SSLSocket`
* [[Celluloid::IO::SSLServer]]: Duck type for Ruby's `OpenSSL::SSL::SSLServer`

### DNS

* [[Celluloid::IO::Resolv]]: Partial duck type for Ruby's `Resolv`