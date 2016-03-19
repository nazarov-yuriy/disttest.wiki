First real usage scenario were appeared during testing project with different major linux versions.  
Kernels 3.9, 3.11, 3.13, 3.15, 3.16, 3.17, 3.19 doesn't boot in qemu, but lts kernels does boot.  
So there is a fix somewhere, let's find out where.  
Lets run different versions of LTS kernel:  
...  
linux-3.18.17        | <KILLED>  
linux-3.18.18        | Linux (none) 3.18.18 #1 Sat Mar 19 05:34:27 CDT 2016 x86_64 GNU/Linux  
...  
So we need to read release notes of linux-3.18.18 to find out what is fixed this issue.