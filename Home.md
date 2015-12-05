Welcome to the cc wiki!

Visit regularly to check updates.

For now, my language processor can scan/tokenize C files. I'm working on an LALR(1) parser generator as well. The parser generator can produce LR(0) automata for now.

Here is the automaton produced for the following grammar for example.

Grammar:
<pre>
Z: E $
E: E + T
E: T
T: id
T: ( E )
</pre>

Automaton:

![LR(0) automaton.](http://s22.postimg.org/oepf4hgf5/chart.png)