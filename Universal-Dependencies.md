## ccomp: clausal complement 

- dependent clause of a verb or adjective
- has an internal subject which functions like an object of the verb/adjective
- clausal complements for nouns are limited to complement clauses with a subset of nouns like "fact" or "report" (such clausal complements are usually finite, though there are occasional remnant English subjunctives)

“He <u>says</u> that you **like** to swim”           ccomp(says, like) <br>
“I am <u>certain</u> that he **did** it”             ccomp(certain, did) <br>
“I admire the <u>fact</u> that you are **honest**”   ccomp(fact, honest) <br>
"We <u>started</u> **digging**"                      ccomp(started, digging) <br>
"The important thing <u>is</u> to **keep** calm"     ccomp(is, keep) <br>
"The problem <u>is</u> that this has never been **tried**"  ccomp(is, tried) <br> 

**UD Note**: In earlier versions of SD/USD, complement clauses with nouns like *fact* or *report* were also analyzed as `ccomp` (e.g. "“I admire the <u>fact</u> that you are **honest**” [ccomp]). However, we now analyze them as `acl`. Hence, `ccomp` does not appear in nominals. This makes sense, since nominals normally do not take core arguments. 