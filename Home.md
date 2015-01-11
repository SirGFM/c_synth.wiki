Welcome to the c_synth wiki!

The wiki is still lacking lots of info, since I'm still writing it. I'll definitely finish it... someday...

## Playing notes

Notes are describe with letters from 'a' to 'g', with the usual notation, i.e.:

| Character | Note        | 
|:---------:|:-----------:|
| 'c'       | Do          |
| 'd'       | Re          |
| 'e'       | Mi          |
| 'f'       | Fa          |
| 'g'       | So          |
| 'a'       | La          |
| 'b'       | Ti          |

Also, the letter 'r' represent a pause.

Example: `c d e f r f f`

# Setting a note duration

...

## MML Grammar

Bellow is defined the grammar recognized by this synthesizer. The start symbol is 'Audio'.

List of nonterminal symbols:
* Audio
* BPM
* done
* tracks
* track
* sequence
* mod
* note (all lower case)
* loop

List of terminal symbols:
* 't'
* ';'
* '$'
* '['
* ']'
* 'l' (lower case 'L')
* 'o'
* '<'
* '>'
* 'v'
* '('
* ','
* ')'
* 'q'
* 'p'
* '%'
* [0-9] (<u>num</u>, for simplicity)
* ['a'-'g'] | 'r' (</u>NOTE</u>, for simplicity, and all upper case)
* '.'
* eof
* eos (end of string, either a '\0' or when the length of the string is reached)
* '' (i.e., the empty string)

List of production rules:
* Audio -> BPM tracks done
* BPM -> 't' <u>num</u> | ''
* done -> eof | eos
* tracks -> track ( ';' track )*
* track -> sequence? '$' sequence | sequence
* sequence -> (mod | note | loop )*
* loop -> '[' sequence ']' <u>num</u>?
* mod -> 'l' <u>num</u>
* mod -> 'o' <u>num</u>
* mod -> '<'
* mod -> '>'
* mod -> 'v' <u>num</u>
* mod -> 'v' '(' <u>num</u> ',' <u>num</> ')'
* mod -> 'q' <u>num</u>
* mod -> 'p' <u>num</u>
* mod -> '%' <u>num</u>
* note -> <u>NOTE</u> <u>num</u>? '.'*
