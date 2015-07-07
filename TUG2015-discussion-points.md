In no order whatsoever:

# 2e going forwards

* Post-TL'15 update policy for LaTeX2e.

* Unicode and encodings:
    * EU1 / EU2 and what should `fontenc` natively support going forwards: having two Unicode encodings is odd but does mean that there can be engine-dependent set up. 
    * What to do about `xunicode` (copy some of it, basically)

* LuaTeX support as per current 'live' discussion on the LaTeX-L list

* If adopting XeTeX/LuaTeX support, do we need to provide engine booleans?

# l3 

* What are we doing about (x)templates? Would a new approach, merging in the ideas from the LDB, give us a better platform ('LaTeX Style Sheets')?

* Case changing/`\lowercase` for `expl3`: we know `\tl_to_lowercase:n` is wrong, just a question of agreeing a way to generate 'odd' chars.

* So how about Github then? 

# misc

* (David, Barbara, Will, ?): What is the canonical source for control sequence names in maths?
