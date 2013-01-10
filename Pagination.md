The naive approach
------------------

Using a PaginationMap
---------------------
OpenStack allows pagination, although in a strange way. You have to pass the *last record on the previous page* plus the page size. Normally, you would expect to be able to pass a page and a page size.

JOSS has functionality with which you can simulate the latter form.

Let's presume you have an account, then you can build up a map like so:

```java
    PaginationMap paginationMap = account.getPaginationMap(10);
```

You will get a map which is capable of converting a page to a marker, like described above. 

If you want to go through all pages, it looks like this:

```java
    for (Integer page = 0; page < paginationMap.getNumberOfPages(); page++) {
        System.out.println("PAGE: "+page);
        for (Container container : account.list(paginationMap, page)) {
            System.out.println(container.getName());
        }
    }
```
This approach also works on StoredObject listings.

Note that the map is static, so if the underlying containers are added or deleted, this will not be shown. You will have to generate a new map to reflect the changed situation.

Filtering
---------
