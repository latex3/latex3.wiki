In no order whatsoever:

# Big issues

* How to jump the chasm?

# 2e going forwards

* Post-TL'15 update policy for LaTeX2e

* Unicode and encodings:
    * EU1 / EU2 and what should `fontenc` natively support going forwards: having two Unicode encodings is odd but does mean that there can be engine-dependent set up
    * What to do about `xunicode` (copy some of it, basically)

* LuaTeX support as per current 'live' discussion on the LaTeX-L list

* If adopting XeTeX/LuaTeX support, do we need to provide engine booleans?

# LaTeX3

(Picking things that seem to need some discussion: there are other minor bits!)

* Review of where we are up to [for David :-)]

* Case changing/`\lowercase` for `expl3`: we know `\tl_to_lowercase:n` is wrong, just a question of agreeing a way to generate 'odd' chars.

* What are we doing about (x)templates? Would a new approach, merging in the ideas from the LDB, give us a better platform ('LaTeX Style Sheets')?

* How do we see document syntax/`xparse`, in particular the space-at-end business but also placement of options args (_cf._ Will's `fontspec` change), native arg types in a new format, recent request on LaTeX-L for new arg types (sub-/super-script)

* So how about Github then? Open contributions/pull request a good thing or not? Technical issues (_cf._ request for `\(pdf)mdfivesum` in XeTeX)

* Left-to-right support, including what should be `expl3` coverage at present, long-term engine support, pushing for one model in XeTeX/LuaTeX, _etc._

* Language support (`babel`-esque but perhaps more akin to `translator` or ...)

* Go through GitHub issues and decide what should be done about most of them?

* 'Certified code'?

# Misc

* (David, Barbara, Will, ?): What is the canonical source for control sequence names in maths?

* File fidelity: reasons for `\(pdf)mdfivesum` in XeTeX request

* `l3build` testing: open pull request