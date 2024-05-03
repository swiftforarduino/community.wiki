### Introduction

People who are new to Swift and who are not from a C/C++ background, once they have got their head around the idea of a kind of “safe by design” high performance language, often ask about array subscripting. After all this is one of the first areas that it’s still easy to make the language crash.

let myArray = [1,2,3]
print(myArray[3]) // BOOM !

And this isn’t abstract. Any experienced Swift programmer has done this in some way or another.

Why isn’t the “indexing” style subscript we are all used to returning an optional? If we had this from day one, everyone would be used to it and a lot of crashes would have been avoided. Sure there would have been some learning curve for people from C but people from other languages may well have found it natural, and some performance downsides but I’m sure the geniuses who built this compiler and standard library would have minimised them (and I genuinely mean geniuses, having talked to a few of them).

An argumentative soul might even go as far as to say “how can you call this language safe, when it has such a glaring safety hole in it that makes it so easy to accidentally crash programs??”

And I don’t think we should as a community ignore such questions or shy away from them.

I can’t speak for the Swift core people, they have undoubtedly written far more elegant and deep pieces on this subject elsewhere (any links and references to content by core team and major contributors on this would be gratefully received to add to this… add in comments).

So it’s just my 2c…

Firstly, there’s a distinction between superficial safety and true safety and I think it’s important.

Secondly, somewhat controversially, I’d argue IMO array indexing is essentially a legacy feature to be avoided, ideally. And that’s where the second part of this blog comes in, and where I’ll get into some fun code examples. :)

### Safety First

What do I mean regarding safety? I think this is philosophically crucial to understand when you’re learning Swift more deeply, why it is how it is, what certain trade offs are about and (most importantly) how you as a budding senior Swift engineer and community contributor (library writer, blogger, etc.) can add to and increase that wall of safety in your own small ways.

The key thing I think is about predictability and in a way consent. You know what you’re trying to achieve and in your expression of it, if the language feels it’s “not sure what you mean” or it “can’t give you what you asked for” then it decides it is safest to crash the program instead of __continuing on in an undefined way__ with its “best guess”. This is really crucial to understand and compare to other C like languages. There are many far better blog pieces (amd videos) about the dangers of undefined behaviour in C. Suffice to say that along with “bad pointer stuff” it is probably the single biggest cause of security holes and difficult to diagnose issues in programs written in the C language family. Crucially, it affects even pretty simple program. Everyone knows how dangerous multi threaded races can be, but many programmers choose to just avoid threading except where essential. You cannot avoid undefined behaviour in many languages. It’s always there lurking.

So I think the designers in the end scratched their head and said “we need some compatibility and performance requirements that make optional return values non ideal… we feel we have no choice but to make array indexing return non optimal values, the most important thing we can do to keep safety is assert on array index out of bounds”. It’s one of those questions that will go around forever.

I’d argue, in a way, the question for them was “given that legacy constraints mean we still have to support array indexing/subscripting in the language, how do we give the best experience for all these balancing, competing design goals?”

Which brings me neatly onto my next point…

### Maybe it’s time we all just stopped using array indexing forever…

Yes, I’m serious. Hear me out. 😄 

