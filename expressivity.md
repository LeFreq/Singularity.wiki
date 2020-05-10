Quantifying language expressivity (or succinctness) or "Ending the Language Wars", based on work by Andre Kolmogorov who invented the field of Algorithmic Information Theory. The basic idea is that you can quantify the complexity of something by measuring how BIG a computer program you need to reproduce the complexity of your desired function.

Let's say you want to explore the notion of quantifying the amount of elegance a programming language provides. That is, the amount a high-level language is able to make the complex simpler via it`s language constructs. Then you can use Algorithmic Information Theory to measure the succintness of your language: how well it reduces the complexity of your code.

Proper expressivity means more than a host of sophisticated constructs for common operations, but also a reduction of ambiguity in what is happening, so that a glance can lead the reader to understand what the programmer was saying.

We'll define this idea of "simplification" as a factor of text-wise reduction (fewer characters needed to express complex concepts (a sort of reversal of Algorithmic Information Theory) or in literature, the equivalent is the use of sophisticated words that say a lot in a few characters without increasing ambiguity of meaning) and another, less easy-to-quantify concept of maintainability.

Fleshing out this latter concept, it is clear it has to do with how easily one can establish programmer consensus for the given task; i.e. how many programmers of the language would put it back the same way you've expressed it or otherwise agree on the best implementation of a given problem.

I will define the Kolmogorov Quotient so that higher numbers for a given language denote a reduction in the complexity (i.e. greater amount of succinctness) of solving the problem in the given language.

Once the basic premise and a methodology above is agreed to, it is only a matter of a rough constant of difference for any specific implementation/architecture. That is, as long as the architecture is the same across all measurements, the number should be valid and comparable between languages.

But it could be implemented something like so: Implement a language that maps machine op-codes to mneumonics (like Assembly) and measure the amount of bytes of machine code to perform a standard suite(*) of common, non-threaded programming tasks (call it: base_language_count). Then code that exact functionality in the language you are wanting to measure (without using external libraries) and count the number of bytes of source code you used (call it: test_language_count).

The expressivity of your language, then is '''base_language_count / test_language_count'''.

This value should always be greater than 1.0, otherwise there was no purpose to your language:  the base language implemented it more succinctly.