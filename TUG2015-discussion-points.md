In no order whatsoever:

* Post-TL'15 update policy for LaTeX2e.

* Unicode and encodings:
    * EU1 / EU2 and what should `fontenc` natively support going forwards: having two Unicode encodings is odd but does mean that there can be engine-dependent set up. 
    * What to do about `xunicode` (copy some of it, basically)

* If adopting XeTeX/LuaTeX support, do we need to provide engine booleans?

* What are we doing about (x)templates? Would a new approach, merging in the ideas from the LDB, give us a better platform ('LaTeX Style Sheets')?

* So how about Github then? 

* Case changing/`\lowercase` for `expl3`: we know `\tl_to_lowercase:n` is wrong, just a question of agreeing a way to generate 'odd' chars.

* (David, Barbara, Will, ?): What is the canonical source for control sequence names in maths?

Plus lots of things that Joseph will have noted down already and I can't remember this second.