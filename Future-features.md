Future features
===============

Object Storage Swift API related functionality
----------------------------------------------
* various If-*-Since parameters -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/retrieve-object.html
* object expire/delete -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/Expiring_Objects-e1e3228.html
* segmenting large uploads -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/large-object-creation.html
* chunking -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/chunked-transfer-encoding.html
* CORS -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/assigning-cors-headers-to-requests.html
* Content encoding -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/enabling-file-compression-with-content-encoding-header.html
* Content disposition (ie, bypassing content handling in the browser, and forcing file save) -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/enabling-browser-bypass-with-content-disposition-header.html
* Versioning -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/Object_Versioning-e1e3230.html
* Paging lists of containers -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/paging-containers.html
* Paging lists of objects -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/paging-objects.html
* Serialized output for containers -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/serialized-output.html
* Fine-grained authorization on containers -> http://docs.openstack.org/api/openstack-object-storage/1.0/content/special-metadata-acls.html
* Pseudo-hierarchies (to emulate directory structures) -> specifically, example 4.36/4.37 (path and delimiter) in http://docs.openstack.org/api/openstack-object-storage/1.0/content/folders-directories.html

Wishlist for JOSS separate from Object Storage functionality
------------------------------------------------------------
* Exception hierarchy for CommandExceptions; so that Spring can use the exceptions to automatically map to responses
* Content-sniffing; make content-sniffing (as opposed to file extension matching) a part of JOSS
* Persistent Mock mode; on-file storage of objects for visual screening purposes and reading of a single directory structure and based on that, building up an in-memory Object Store
