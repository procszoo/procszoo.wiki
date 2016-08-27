If we create a new *user namespaces*, then, what *users* and *groups* memberships we expect to see in it? Let's find out the answer from a *user namespace*. We need some tools to do that. Pls make sure install such tools before trying follows steps. Here we use the [procszoo](https://github.com/xning/procszoo.git).

First, let's just create a *new user namespaces* and see the system's default behaviors.

Before we creating any namespaces, there is a existed namespeace which is created by the kernel when the system start. We call this namespace as the root namespaces. 

Before we creating a new *user namespaces*, the *users* and *groups* memberships in the interactive shell is as follows

>     nerd@ubuntu:~/Public/projects/procszoo/bin$ ./mamaji -l | xargs -I{} echo '>     {}'
>     Type                  Name             ID          
>     real user             nerd             1000        
>     effective user        nerd             1000        
>     saved user            nerd             1000        
>     real group            nerd             1000        
>     effective group       nerd             1000        
>     saved group           nerd             1000        
>     supplementary group   adm              4           
>     supplementary group   cdrom            24          
>     supplementary group   sudo             27          
>     supplementary group   dip              30          
>     supplementary group   plugdev          46          
>     supplementary group   lpadmin          113         
>     supplementary group   sambashare       128         
>     supplementary group   libvirtd         131         
>     supplementary group   nerd             1000 
>     nerd@ubuntu:~/Public/projects/procszoo/bin$ 

The what is if we create a new *user namespcaes*?

>     nerd@ubuntu:~/Public/projects/procszoo/bin$ ./richard_parker --no-maproot # default will map root automatically
>     nobody@ubuntu:~/Public/projects/procszoo/bin$ ./mamaji -l 2>&1 | xargs -I{} echo '>     {}'
>     Type                  Name             ID          
>     real user             nobody           65534       
>     effective user        nobody           65534       
>     saved user            nobody           65534       
>     real group            nogroup          65534       
>     effective group       nogroup          65534       
>     saved group           nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     nobody@ubuntu:~/Public/projects/procszoo/bin$

It's obvious that if we don't map *users* and *groups* to the new *user namespaces*, we only get a toy shell. Sure you can try it and find some fun, but such shell nearly useless. Hence let's map some *users* and *maps*.

>     nerd@ubuntu:~/Public/projects/procszoo/bin$ ./richard_parker --group-map '1 1 2000'
>     root@ubuntu:~/Public/projects/procszoo/bin# ./mamaji -l | xargs -I{} echo '>     {}'
>     Type                  Name             ID          
>     real user             root             0           
>     effective user        root             0           
>     saved user            root             0           
>     real group            root             0           
>     effective group       root             0           
>     saved group           root             0           
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   nogroup          65534       
>     supplementary group   root             0           
>     root@ubuntu:~/Public/projects/procszoo/bin#

You see, **we are the root**. If we're crackers, we have done a good job.

Hope the above outputs doesn't confuse you. Do I tell you that the *richard_parker* will automatically map your current user to the superuser? We run the above *richard_parker* like this

>     # not really work command, just to show you what happened
>     nerd@ubuntu:~/Public/projects/procszoo/bin$ ./richard_parker --user-map "0 euid 1" --group-map '0 egid 1'

Do you find a vulnerability in these above steps? Yes. Wow, you're so smart. There is a [CVE-2014-8989](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-8989) for this. But it's not easy to read and understand this official document. Let's try to explain it simply (and clearly I hope).

Just as the above steps shows, a normal user, *nerd*, mapped to superuser, *root*. Hence the *nerd* user can do some actions that require super privileges in the new *user namespaces*. That's the point.

Suppose we create a file that each other user and each group could write it except one of the supplementary groups that the *nerd* user belongs. Hence, in the root namespace and the new *user namespaces*, 'nerd' user cannot write the file.

But in the new *user namespaces*, 'nerd' user is the superuser. Hence he could drop the supplementary group by calling [setgroups(2)](http://linux.die.net/man/2/setgroups). After that, he doesn't belong to the supplementary group. Then, he could write the file now. For more detail, please read [The trouble with dropping groups](https://lwn.net/Articles/621612/) and [User namespaces and setgroups()](https://lwn.net/Articles/626665/).

The Linux kernel [patch](http://paste.fedoraproject.org/415070/) add *setgroups* to resolve this issue.
