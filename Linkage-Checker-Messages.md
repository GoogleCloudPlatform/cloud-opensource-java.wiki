# Class XXX is not found

This message indicates that the class XXX is not found in the class path while some classes have references to the class.

Example message:

```
Class com.ning.compress.lzf.LZFChunk is not found;
  referenced by 1 class file
    io.grpc.netty.shaded.io.netty.handler.codec.compression.LzfEncoder (io.grpc:grpc-netty-shaded:1.30.0)
```

# XXX's field YYY is not found

This message indicates that the class XXX is the class path does not have the field YYY, while some classes have references to the field.

```
(io.grpc:grpc-core:1.29.0) io.grpc.internal.GrpcAttributes's field ATTR_LB_ADDRS is not found;
  referenced by 1 class file
    io.grpc.grpclb.GrpclbConstants (io.grpc:grpc-grpclb:1.28.1)
```

