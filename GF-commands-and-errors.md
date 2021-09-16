Grammatical Framework (GF) trivia.

## GF commands

* `gf MicroResGer.gf` (RES)
* `i MicroLangGer.gf` (LANG)
* `i -retain filename` (RES/LANG)
* `p "some sentence string"` - for parsing a sentence 
* `l baby_N` - linearize the baby noun
* `l Pred(This Fish) Delicious` --> linearize "this fish is delicious"
* `gr` - generate a random sentence
* `gr | l` - generate random sentence and linearize it
* `-tr` - trace option (e.g. `gr -tr | l`)
* `-number=x` - generate an x number of sentences
* `empty` - to empty the grammar that we have imported
* `parse "some sentence string" | l` - parse and linearize a sentence
* `p -cat=N "doctor"` - to parse a string
* `cc regNoun "baby"` - to compute an expression
* `quit` - quit the program

## GF errors
- "Category S is not in scope" - you probably didn't import the MicroLang.gf (`i <MicroLang.gf>`) file in the shell properly. When this appeared for me, I had accidentaly launched the MicroRes file twice. Complete error message: <br>
`Category S is not in scope` <br>
`CallStack (from HasCallStack):` <br>
`error, called at src/compiler\GF\Command\Commands.hs:880:38 in gf-3.10-KsuFzS71LvAF6igjBc58S0:GF.Command.Commands` <br>