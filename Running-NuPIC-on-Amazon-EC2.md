> Source: [Successful build on Amazon EC2 free instance](http://lists.numenta.org/pipermail/nupic_lists.numenta.org/2013-June/000317.html)

I was able to successfully build and run the tests.

All the problems I encountered were related to the setup of the OS image.
I had to install following packages:
yum groupinstall "Development Tools"
yum install python-devel
yum install openssl-devel

I also ran into g++ internal error. After searching on the web, it turned out  that there wasn't enough memory for the compiler to complete its job.

I followed instructions suggested on this thread: <https://forum.litecoin.net/index.php?topic=2416.0> to define swap file and that solved the problem.