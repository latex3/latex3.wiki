# Possible extensions/additions to l3kernel/expl3

### l3expan

Expansion functions with an `x` argument are non-expandable of course. This allows faster argument manipulation:

    \cs_new:Npn \exp_args:NVnx #1#2#3#4
      { \use:x { \exp_not:N #1 { \exp_not:V #2 } { \exp_not:n {#3} } {#4} } }

A slightly slower option which is closer in spirit to the `\::V \:::` idea is (better names needed)

    \cs_new_protected_nopar:Npn \exp_args:NVnx { \x::V \x::n \x::x \x::: }
    \cs_new_protected:Npn \x::V #1 \x::: #2 #3 { #1 \x::: { #2 { \exp_not:V #3 } } }
    \cs_new_protected:Npn \x::n #1 \x::: #2 #3 { #1 \x::: { #2 { \exp_not:n {#3} } } }
    \cs_new_protected:Npn \x::x #1 \x::: #2 #3 { #1 \x::: { #2 {#3} } }
    \cs_new_protected:Npn \x::: #1 { \use:x { \exp_not:N #2 } }

### l3msg

For hard-wrapping of message text, it would be helpful to have an "indent" function (`\msg_indent:n`) that could help produce output like

    ------------------------------------
    | hello, this is some information:
    |     and this is indented text that
    |     wraps to a certain indent
    ------------------------------------

I'm reasonably sure this would slot into the line-breaking routine fairly easily (going on what I did for hardwrap, at least), it's just a matter of ploughing through it.
