
Testing interop between zig and c.

How can we export headers from zig?
```
zig build-lib src/test.zig -femit-h=test.h
```
does not seem to produce any header file.