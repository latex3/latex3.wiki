# Possible extensions/additions to l3kernel/expl3

### l3basics

We already have `\use:n`, `\use:x`, and `\use:c`. Perhaps `\use:V` and `\use:v` could be useful (rather than having to worry about what variable is being unpacked, e.g., as a replacement for `\int_use:N` and `\tl_use:N`).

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
