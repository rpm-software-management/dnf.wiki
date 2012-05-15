* see existing Fedora/RH plugins for an idea of what they're doing.

== Notes ==
* difference between contents of yumbase.tsInfo pre-resolve and post-resolve (pre-resolve what we want dnf to do, post-resolve what the resolver thinks should happen; packages can of course be added but also dropped (dependencies missing, pkg already installed)