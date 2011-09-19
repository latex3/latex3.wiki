# Possible extensions/additions to l3kernel/expl3

### l3msg

For hard-wrapping of message text, it would be helpful to have an "indent" function (`\msg_indent:n`) that could help produce output like

    ------------------------------------
    | hello, this is some information:
    |     and this is indented text that
    |     wraps to a certain indent
    ------------------------------------

I'm reasonably sure this would slot into the line-breaking routine fairly easily (going on what I did for hardwrap, at least), it's just a matter of ploughing through it.
