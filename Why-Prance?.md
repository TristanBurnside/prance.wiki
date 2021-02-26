## What is Prance?

Prance is a language designed for protocol oriented programming. In this paradigm, protocols and composition are preferred over inheritance when creating shared behaviour. To encourage this, prance is an object oriented language with similar syntax to Swift but without any type inheritance.

## Why was it created?

Two reasons:
1. I wanted a way to practice these concepts without falling back on old habits.
2. I wanted to try creating an LLVM frontend using Swift and see what unusual patterns it would enable.

## Who should use Prance?

Currently, no one. You should assume that products created by the prance compiler are neither performant nor correct. For example, every instance of a custom type is leaked, the Prance compiler does not allow for **any** freeing of memory. 

Eventually Prance will be aimed at those wanting to learn about and practice protocol oriented programming concepts.