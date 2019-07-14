I was never comfortable in Bash. Doing anything that didn't fit in one line filled me with doubt. Did this piece of Bash do what I thought it would do?

It almost never did. Forgivingly, Bash let me use undefined variables. Bash let me continue executing dangerous commands even after an error had put my script in a broken state. The simplest of calculations I often got wrong. Anything interesting required learning some arcane language like `sed` and `awk`. Not to mention literally hundreds of tiny, faulty parsers I've written over the years to deal with one-of-a-kind textual output from commands.

So I started to imagine what a terminal might look like, if freed from the constraints of the 1970'ies.


# Not Throwing the Baby Out with the Bathwater

Programmatic, interactive access to the operating system is a great achievement of Unix, and something that I rely on completely in my daily interaction with computers.

I do a lot of remote server administration using the very same interface, via SSH. I wouldn't want to be stuck without that.

The ability to compose commands together with pipes is what lets you solve certain things quickly in Bash. In general, composition has to be front and center in order to solve larger problems effectively.


# One Year Later

![TopShell screenshot](https://user-images.githubusercontent.com/78472/61188056-fd27ac00-a679-11e9-9f17-cc10a709cae3.PNG)
