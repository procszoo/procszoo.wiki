Tell truth, I don't like the *spawn_namespaces* method implementation, But I don't find a better way to replace it. The *spawn_namespace* is a 3-processes model, compared with the unshare(1) 2-processes model

     r1, w1 = os.pipe()
     r2, w2 = os.pipe()
     pid = os.fork()
     if pid0 == 0:
         # parent_process
         r3, w3 = os.pipe()
         r4, w4 = os.pipe()
         pid1 = os.fork()
         if pid1 == 0:
             unshare(...)
         else:
             ... ...
     else:
         # top_process

The pipes' file descriptors are distributed as following
