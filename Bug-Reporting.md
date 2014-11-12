Weak dependencies
=================

As there are no rules how to use weak dependencies now and DNF will be the reference implementation of this, we need to know uncommon packagers use cases. If you found that DNF should proceed the transaction other way, report a [bug](https://bugzilla.redhat.com/enter_bug.cgi?product=Fedora&component=dnf) with:

* "[weak deps]" summary prefix
* command line executed
* post link to custom COPR, so we can reproduce it easily
* write "expected" result

then RPM team decides how DNF should act, change it accordingly and document
this case.

Metadata download problem
=========================

If an error messages occur during downloading of metadata of repositories or packages, file a [bug](https://bugzilla.redhat.com/enter_bug.cgi?product=Fedora&component=dnf) with:

* "[metadata]" summary prefix
* command line executed
* arhive of `/var/cache/dnf` directory.

Depsolving problem
==================
When you think DNF pulled in more packages than it should or you see error after these lines:
```
--> Starting dependency resolution
--> Finished dependency resolution
```
and you already have tried new switches introduced in DNF [`--allowerasing`](http://dnf.readthedocs.org/en/latest/command_ref.html?highlight=allowerasing#options) or [`--forcebest`](http://dnf.readthedocs.org/en/latest/command_ref.html?highlight=forcebest#options),
report a [bug](https://bugzilla.redhat.com/enter_bug.cgi?product=Fedora&component=dnf) with:
* "[depsolve]" summary prefix
* command line executed
* attach debugdata (outputs in current directory while using `--debugsolver` switch within command line)