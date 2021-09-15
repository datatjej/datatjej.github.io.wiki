* `gf MicroResGer.gf` (RES)
* `i MicroLangGer.gf` (LANG)
* `i -retain filename` (RES/LANG)
* `P "some sentence string"` - for parsing a sentence 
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