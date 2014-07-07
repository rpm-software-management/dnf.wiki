The original `DNF bugzilla <https://bugzilla.redhat.com/show_bug.cgi?id=1107973>`_.

For the sake of this page, let's have package ``A-1`` being renamed to ``B-1`` with a subpackage ``B-1-sub``

Our options:

The Yum Approach
----------------

Equivalent to considering all packages obsoleting A to the new package and its subpackages.  We're reluctant to use that as 3rd party repos can easily mess it up.
