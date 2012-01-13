# Possible extensions/additions to l3kernel/expl3

### l3basics

* We already have `\use:n`, `\use:x`, and `\use:c`. Perhaps `\use:V` and `\use:v` could be useful (rather than having to worry about what variable is being unpacked, e.g., as a replacement for `\int_use:N` and `\tl_use:N`).

* Better error message for the case `\cs_new:Npn test: { }`. Currently it's "Command `t` is already defined".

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

### l3prg

Formalize the structure `\prg_map_break: ... \prg_break_point:n { }`. Perhaps deprecate all `\seq_map_break:` and friends in favor of `\prg_map_break:`, since they are all set equal to each other.

### l3prop

Optimize `\prop_put:Nnn` as something like (plus suitable `\tl_to_str:n` of the key)

    \cs_new_protected:Npn \prop_put:Nnn #1#2#3
      {
        \cs_set:Npn \prop_tmp:w ##1 \q_prop #2 \q_prop ##2 \q_prop #2 \q_prop ##3 \q_stop
           { \tl_set:Nn #1 { ##1 \q_prop #2 \q_prop ##2 \q_prop } }
        \exp_after:wN \prop_tmp:w #1 #2 \q_prop {#3} \q_prop #2 \q_prop {#3} \q_prop \q_stop
      }

(This does not quite work: `##2` is unbraced.) Also optimize the rest of the prop module: it is used extensively in real-world documents.