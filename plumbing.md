The Kernel has many subsystems and it's own unique tools, used exclusively in the Kernel.

## Tools 

1. [QEMU](https://www.qemu.org/) 

Quick Emulator, is an emulator and a virtualizer written by Fabrice Bellard. 

Probably the most important tool alongside busybox. 

2. [busybox](https://busybox.net/)

The statically linked all-in one executable, which includes GNU-Coreutils, shell(bash) and more. 

3. [virtme-ng](https://github.com/arighi/virtme-ng)

Andrea Righi's tool which decreases the time to compile the Kernel. 

Based on [virtme](https://git.kernel.org/pub/scm/utils/kernel/virtme/virtme.git) by Andy Lutormiski.

There are many guides/tutorials on virtme-ng from Andrea himself in [kernel-recipes](https://www.youtube.com/watch?v=pw0kA9w3kUo) and [lfx-mentorship](https://www.youtube.com/watch).

[debconf 2025](https://www.youtube.com/watch?v=mEiGuiT8S2w) also has a talk on it as well. 


lwn.net's [Faster kernel testing with virtme-ng](https://lwn.net/Articles/951313/) also discusses virtme-ng in detail.

4. [b4](https://b4.docs.kernel.org/en/latest/#)

`b4` is a tool written in Python to facilitate the process of sending patches.

5. [coccinelle](https://coccinelle.gitlabpages.inria.fr/website/)

[`coccinelle`](https://coccinelle.gitlabpages.inria.fr/website/) is a tool written in Ocaml and Python in order to specify desired matches and transformations in C code. 

The Kernel documentation has a dedicated page on [coccinelle](https://docs.kernel.org/dev-tools/coccinelle.html) as well.


## Kernel Plumbing

1. [elfutils](https://sourceware.org/elfutils/)

Libraries such as `libelf` are a requisite in order to compile the Kernel. 
