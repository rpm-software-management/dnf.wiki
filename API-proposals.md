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

#### Stuff wanted by `fedup`
##### A dnf.Base object that uses the CLI's output methods.
This is awkward and uses lots of non-public API:

    base = dnf.cli.cli.BaseCli()
    # create callback objects
    repo_progress, base.ds_callback = base.output.setup_progress_callbacks()
    dl_progress = dnf.cli.progress.MultiFileProgressMeter(fo=sys.stdout)
    key_import = output.CliKeyImport(base, base.output)
    # ... set up repos, then set their callback objects ...
    base.repos.all().set_progress_bar(repo_progress)
    base.repos.all().set_key_import(key_import)
    # ... prepare transaction, then download packages ...
    base.download_packages(pkglist, progress=dl_progress)

##### Create `dnf.repo.Repo` objects from scratch (for `--instrepo`)
* Need to apply substitutions to Repo.name, Repo.metalink, etc.
  * Substitution normally only happens as the file is read from disk (see [`dnf.conf.read.RepoReader._get_repos()`](https://github.com/rpm-software-management/dnf/blob/c28164e/dnf/conf/read.py#L81))
* Need to also append CACHEDIR_SUFFIX (`$basearch/$releasever`) when setting Repo.cachedir

##### Grab arbitrary files from a Repo
For fetching `.treeinfo`, `vmlinuz`, `upgrade.img`. `dnf.repo.Repo.get_handle()` exists, but it's very
difficult to get the handle to work as expected.

    h = repo.get_handle()
    h.destdir = repo.cachedir
    if os.access(h.metalink_path, os.R_OK):
        h.mirrorlist = h.metalink_path
    elif os.access(h.mirrorlist_path, os.R_OK):
        h.mirrorlist = h.mirrorlist_path
    h.fetchmirrors = True
    h.yumdlist = []
    h.perform() # set up h.mirrors
    with open(os.path.join(h.destdir, ".treeinfo"), "w+") as fo:
        librepo.download(".treeinfo", fo.fileno(), handle=h)

(It's also possible that `.treeinfo` parsing etc. should be added to librepo itself.)