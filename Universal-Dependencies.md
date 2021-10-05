Notation: the words in **bold** are dependents to the <u>underlined</u> words. 

## ccomp: clausal complement 

- dependent clause of a verb or adjective
- has an internal subject which functions like an object of the verb/adjective

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “He <u>says</u> that you **like** to swim”   |  ccomp(says, like)   |
| “I am <u>certain</u> that he **did** it”     |  ccomp(certain, did) |
| "We <u>started</u> **digging**" | ccomp(started, digging)      |
| "The important thing <u>is</u> to **keep** calm" | ccomp(is, keep)  |
| "The problem <u>is</u> that this has never been **tried**"  | ccomp(is, tried)  |

**UD Note**: In earlier versions of SD/USD, complement clauses with nouns like *fact* or *report* were also analyzed as `ccomp` (e.g. "“I admire the <u>fact</u> that you are **honest**” [ccomp]). However, we now analyze them as `acl`. Hence, `ccomp` does not appear in nominals. This makes sense, since nominals normally do not take core arguments. 

## xcomp: open clausal complement 

- dependent clause of a verb or an adjective without its own subject
- the reference of the subject is necessarily determined by an argument external to the xcomp
- these complements are always non-finite 
- complements (arguments of the higher verb or adjective) rather than adjuncts/modifiers

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “He says that you <u>like</u> to **swim**” |  xcomp(like, swim)   |
| “I am <u>ready</u> to **leave**” |  xcomp(ready, leave) |
| “Sue <u>asked</u> George to **respond** to her offer” | xcomp(asked, respond) |
| "I <u>consider</u> him a **fool**" | xcomp(consider, fool)  |
| "I <u>consider</u> him **honest**" | xcomp(consider, honest)  |
| "She <u>looks</u> very **beautiful**" | xcomp(looks, beautiful)  |

## acl: clausal modifier of noun (adnominal clause)

- finite and non-finite clauses that modify a nominal

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “The <u>issues</u> as he **sees** them” |  acl(issues, sees)   |
| "There are many online <u>sites</u> **offering** booking facilities"|  acl(sites, offering) |
| “I have a <u>parkeet</u> **named** Cookie” | acl(parakeet, named) |
| "I just want a simple <u>way</u> to **get** my discount." | acl(way, get)  |
| "<u>She</u> entered the room **sad**" | acl(she, sad) |
| "He painted the <u>model</u> **naked**" | acl(model, naked) |

## acl:relcl: relative clause modifier

- used for a relative clause modifying a noun
- is always finite

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “I saw the <u>book</u> which you **bought**” |  acl:relcl(book, bought)   |
| “I saw the <u>man</u> you **love**” |  acl:relcl(man, love)   |

## advcl: adverbial clause modifier

- a clause which modifies a verb or other predicate (adjective, etc.), as a modifier not as a core complement
- Ex: temporal clause, consequence, conditional clause, purpose clause, etc.
- MUST BE CLAUSAL, otherwise it's an `advmod` 

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “The accident <u>happened</u> as night was **falling**” |  advcl(happened, falling)   |
| "If you **know** who did it, you should <u>tell</u> the teacher"|  advcl(tell, know) |
| “He <u>talked</u> to him in order to **secure** the account” | advcl(talked, secure) |
| "He was <u>upset</u> when I **talked** to him" | advcl(upset, talked)  |

## conj: conjunct

- the relation between two elements connected by a coordinating conjunction, such as *and*, *or*, etc. 
- the head of the relation is the first conjunct and all the other conjuncts depend on it via the `conj` relation.

| example | dependency(head, dependent) |
| ----------- | ----------- |
| “Bill is <u>big</u> and **honest**” |  conj(big, honest)   |
| "<u>Veni</u>, **vidi**, **vici**"|  conj(veni, vidi/vici) |

## parataxis: parataxis

-  a relation between a word (often the main predicate of a sentence) and other elements, such as a sentential parenthetical or a clause after a “:” or a “;”, placed side by side without any explicit coordination, subordination, or argument relation with the head word