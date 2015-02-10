Write down here the functions you need for your plugins/tools and your use cases.

Stuff used by config-manager plugin:
attributes
* (dnf.Plugin).cli.main_setopts, self.cli.repo_setopts - read global dnf options
* (dnf.plugin).base.conf.reposdir - read global configuration
functions
* (dnf.Plugin).base.output.fmtSection()
* (dnf.Plugin).base.conf.dump()
* (dnf.repo.Repo).dump()
* dnf.util.ensure_dir()
* dnf.conf.parser.substitute()

* dnf.util.urlopen() - modified to respect global proxy settings for non-repo downloads
* way to read current value of configuration options (no matter where it was set - dnf.conf / xxx.repo / hardwired default), see dnfpluginscore.lib.current_value()

* dnf.package.Package - add API to return full package spec as defined in doc (i.e. "%s-%s%s-%s.%s" % (n, ('' if e is None or e == '' else e + ':'), v, r, a)
                      - str(package) returns package name which does not contain epoch
