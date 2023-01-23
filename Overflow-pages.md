## Motivation
In the current implementation of a b-tree node can store only a fixed amount of bytes, which is defined at the tree initialisation. This limit is defined by size of a page holding node. This implies a limit on the tuple (key + value) size, which would guarantee that N of such tuples would fit into a single page (where N is a degree of a b-tree). It is inefficient to make one page big enough to hold all the data of a practically unlimited tuples (<2^32 in length, or 4gb). This would not only mean that this GB-sized pages are loaded into RAM, but also that space on a disk is wasted if most of the tuples are small in size.

## Problem
Need to store tuples which size is not limited to a page size. 
 
## Design
Here overflow pages will be introduced. Now tuples belonging to a node may be stored in several pages. These pages form a linked list. Node is still logically assigned with a single page and it's ID, but this page may reference another (overflow) page, which may also reference another page and so on. Overflow page will hold 'tail' of a tuple which did not fit into main page. 

## Layout
- Main page header: flags [1 byte], tuples count [4 bytes], overflow page id [4 bytes]
- Overflow page header: tuples count [4 bytes], overflow page id [4 bytes]
- First 4 bytes of each tuple in the main page now define the id of tuple in the overflow page
- Each overflow page contain an 'offsets' section, the order of offsets is not sorted in 'key order', offsets are defined only for overflowed tuples
 
## Operations

### Add

### Update

### Get
