A normal top-level makefile for a project will normally be very simple. 

    include $(CONCERTO_ROOT)/rules.mak

That's it. The default assumptions about how your projects are structured are as follows:

+ `&lt;project&gt;`
 + `source/`
 + `include/`
 
Folders under `source/` will be scanned recursively for `concerto.mak` files. 