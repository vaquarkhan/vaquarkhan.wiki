
Rows in HBase are sorted lexicographically by row key. This design optimizes for scans, allowing you to store related rows, or rows that will be read together, near each other



### Hotspotting

Hotspotting occurs when a large amount of client traffic is directed at one node, or only a few nodes, of a cluster. This traffic may represent reads, writes, or other operations. The traffic overwhelms the single machine responsible for hosting that region, causing performance degradation and potentially leading to region unavailability. This can also have adverse effects on other regions hosted by the same region server as that host is unable to service the requested load. 

![Alt Text](https://ikailansays.files.wordpress.com/2011/01/hd-tablet-splitting.jpg?w=791&h=1024)

![Alt Text](https://ikailansays.files.wordpress.com/2011/01/tablet-splitting-randomly-distributed-keys.jpg?w=768&h=593)

![Alt Text](https://ikailansays.files.wordpress.com/2011/01/tablet-splitting-monotonically-increasing-keys.jpg?w=768&h=593)

 images found on ikaisays.com

### Salting

Salting in this sense has nothing to do with cryptography, but refers to adding random data to the start of a row key. In this case, salting refers to adding a randomly-assigned prefix to the row key to cause it to sort differently than it otherwise would. The number of possible prefixes correspond to the number of regions you want to spread the data across. Salting can be helpful if you have a few "hot" row key patterns which come up over and over amongst other more evenly-distributed rows.

### Hashing
Hashing. Instead of a random assignment, you could use a one-way hash that would cause a given row to always be "salted" with the same prefix, in a way that would spread the load across the regionservers, but allow for predictability during reads. 


### Reversing the Key
Another common technique for preventing hotspotting is to reverse a fixed-width or numeric row key so that the part that changes the most often is first.


There are some general guidelines to be followed in order to devise a good design :

- Keep the rowkey as small as possible.

- Avoid using monotonically increasing rowkeys, such as timestamp etc. This is a poor shecma design and leads to RegionServer hotspotting. If you can't avoid that use someway, like hashing or salting to avoid hotspotting.

- Avoid using Strings as rowkeys if possible. String representation of a number takes more bytes as compared to its integer or long representation. For example : A long is 8 bytes. You can store an unsigned number up to 18,446,744,073,709,551,615 in those eight bytes. If you stored this number as a String -- presuming a byte per character -- you need nearly 3x the bytes.

- Use some mechanism, like hashing, in order to get uniform distribution of rows in case your regions are not evenly loaded. You could also create pre-splitted tables to achieve this.


----------------
- https://archive.cloudera.com/cdh5/cdh/5/hbase-0.98.6-cdh5.2.0/book/rowkey.design.html
- https://hbase.apache.org/book.html#rowkey.design
- https://sematext.com/blog/hbasewd-avoid-regionserver-hotspotting-despite-writing-records-with-sequential-keys/
- https://www.oreilly.com/library/view/modern-big-data/9781787122765/05504bf9-5785-4986-bbdb-af9abfa06365.xhtml
- https://www.ibm.com/support/knowledgecenter/en/SSWSR9_11.4.0/com.ibm.swg.im.mdmhs.pmebi.doc/topics/bestpractice_loadhbase.html
- https://www.youtube.com/watch?v=5ajGndE4unQ
- https://www.youtube.com/watch?v=x2_seGBkmLI