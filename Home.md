# Welcome to the iOS-on-QEMU wiki!

_The project is under active development, if you want to contribute please DM [@alephsecurity](https://twitter.com/alephsecurity) or [@JonathanAfek](https://twitter.com/JonathanAfek)._

**Here we publish all the documentation related to the project that is not covered in our [blog](https://alephsecurity.com).**

- To run iOS 12.1 on QEMU follow this [tutorial](https://github.com/alephsecurity/xnu-qemu-arm64/wiki/Build-iOS-on-QEMU).

- This project works on QEMU with KVM! Check [this blog post](https://alephsecurity.com/2020/07/19/xnu-qemu-kvm) for more information.

- We have implemented multiple GDB [scripts](https://github.com/alephsecurity/xnu-qemu-arm64-tools/tree/master/gdb) that will help you to debug the kernel:
  - List current/user/all tasks in XNU kernel.
  - List current/user/all threads in XNU kernel.
  - Print the information about specific task/thread.
  - Many more :).

- To disable ASLR in DYLD shared cache follow this [tutorial](https://github.com/alephsecurity/xnu-qemu-arm64/wiki/Disable-ASLR-for-dyld_shared_cache-load).

- Follow [here](https://alephsecurity.com/2020/03/29/xnu-qemu-tcp-tunnel/) to learn about how we've implemented the TCP tunneling.

- Follow the [code](https://github.com/alephsecurity/xnu-qemu-arm64/blob/master/hw/arm/n66_iphone6splus.c) to see all the patches we've made to the iOS kernel for this project:
  - Disable the Secure Monitor.
  - Bypass iOS's CoreTrust mechanism.
  - Disable ASLR for user mode apps.
  - Enable custom code execution in the kernel to load our own IOKit iOS drivers.
  - Enable KVM support.
  - Support getting TFP0 in usermode applications.
  



---

For more information about this research and many others, follow the AlephSecurity [blog](https://alephsecurity.com).

If you have encountered any problem with the documentation please let us know by creating an issue or DM us on [twitter](https://twitter.com/alephsecurity).

Enjoy :)