Releases
========

v0.3.0
------
Theme: *CloudVPS feedback incorporated*
* added auto-reconnect after token expiration implemented
* added auto-discovery of object-store Catalogs
* added end point selection based on region preference
* added tenant support

v0.2.0
------
Theme: *Subjected to internal 42 review*
* converted InputStreamWrapper to InputStream subclass
* return Containers and StoredObject as List instead of array[]
* implements Callable interface for all AbstractCommand
* use Closeable for AbstractCommand (added bonus: works for try-with-resources in Java 7 as well)
* refactored client interface from Facade to ActiveRecord pattern

v0.1.0
------
First release with the basic authentication, account and object access
