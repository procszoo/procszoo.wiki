Tell the truth, I really don't like the *spawn_namespaces* method implementation. But at least now I don't find a better way to replace it.

Comparing with the [unshare(1)](http://man7.org/linux/man-pages/man1/unshare.1.html) 2-processes model, the *spawn_namespace* is a 3-processes model. The *spawn_namespaces* method will use 4 pipes and 8 file descriptors to synchronize the 3 processes. We name these 3 processes as "top_process", "parent_process", and "worker_process". The 3 processes relations are as follows
 
     r1, w1 = os.pipe()
     r2, w2 = os.pipe()
     pid = os.fork()
     if pid0 == 0:
         # parent_process
         r3, w3 = os.pipe()
         r4, w4 = os.pipe()
         pid1 = os.fork()
         if pid1 == 0:
             # worker_process
             unshare(...)
         else:
             ... ...
     else:
         # top_process

How do these pipe file descriptors are distributed in the 3 processes and how does the *spawn_namespaces* method uses these pipes' file descriptors are as follows

[[images/spawn-namesapces-method-work-flow.png]]
