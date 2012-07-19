* has to happen sooner or later
* should be done before the API hits 1.0
* in Fedora needs to be coordinated with Anaconda migration to Python 3
** this is the major showstopper now.
* many good lofty reasons, practical ones: saner UTF8 support, fixed [https://bugzilla.redhat.com/show_bug.cgi?id=841152 readline problems].
* we can always start running nosetests under python3 or via 'python -3'
* libs below need to migrate too (hawkey, '''urlgrabber''')
** I wouldn't hesitate twice to fork urlgrabber if the upstream seems reluctant.

== Biggest Pains ==
* default relative imports ("All import forms not starting with . are interpreted as absolute imports. (PEP 0328)")
* "/" division
* print statement

== References ==
* [python3porting.com]
* [http://docs.python.org/release/3.0.1/whatsnew/3.0.html]