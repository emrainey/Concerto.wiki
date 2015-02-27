A normal top-level makefile for a project will normally be very simple. 

    include $(CONCERTO_ROOT)/rules.mak

That's it. You can either set the `CONCERTO_ROOT` in your environment or include it in the `Makefile`. The default assumptions about how your projects are structured are as follows:

+ `<project>`
 + `source/`
 + `include/`
 
Folders under `source/` will be scanned recursively for `concerto.mak` files. 

## Makefiles for normal targets

### Executable 

    include $(PRELUDE)
    TARGET:=mybin
    TARGETTYPE:=exe
    CSOURCES:=main.c
    include $(FINALE)