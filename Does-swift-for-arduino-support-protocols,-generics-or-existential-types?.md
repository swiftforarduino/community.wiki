## Q: 

If classes aren't supported, I assume protocols and existential types also aren't?

## A:

Protocols are supported and you can use them as generic constraints.

So you can say that a struct implements a protocol. And you can use generics. In many cases it will work. The issue is like you suggested _existential containers_. You can’t type stuff to a protocol. The witness table support isn’t in the runtime yet.

The runtime is very limited. Partly because it’s been a little time consuming porting it. But also in most cases it produces badly optimised code that has lots of indirection you don’t want.

It’s an evolving area. We will probably add support. I sort of want to investigate the options because I’d really like it if the compiler emitted a warning like “this is unspecialised generic code or existential containers and could impact performance, we suggest you do this instead XXX”

[Some thoughts on the philosophy behind this...](philosophy)

And a big missing piece at the moment is ARC. The raw implementation depended on GCD or pthreads which are simply not available on this type of processor.

I think the unofficial plan is some day to figure out a “single threaded ARC”. It just didn’t make the cut for 4.0. You have to make a call otherwise things run on in development forever!

