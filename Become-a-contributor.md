This page provides list of tasks with hints for DNF contributor starters. If you want to become DNF contributor and have your name sign in authors file then choose the task, start hacking and create pull request.

***

### ~~Implement dnf repoquery `--alldeps` functionality from repoquery [1]~~ [done]

Requirements:
- `yum install dnf repoquery`
- cloned dnf-plugins-core (`git clone https://github.com/rpm-software-management/dnf-plugins-core`)
- have github account

Tasks:
- [ ] fork repo [0] from github web API
- [ ] make this option valid only with `--whatrequires` option
- [ ] get all files of *whatrequired* package (pkg.files) [2] and for each add found requiring the file (`query().filter(file=<file>)`) [3] to the result set
- [ ] get all provides of *whatrequired* package (pkg.provides) [2] and for each add found requiring the provide (`query().filter(requires=<provide>)`) [3] to the result set
- [ ] compare result of `dnf repoquery --setopt=plugin_path=<path> --whatrequires --alldeps ...` and `repoquery --whatrequires --alldeps ...`
- [ ] commit (add "... (RhBug:1186689)" to message), push to your forked repo and make pull request

Reference:

[0] https://github.com/rpm-software-management/dnf-plugins-core

[1] http://linux.die.net/man/1/repoquery

[2] http://dnf.readthedocs.org/en/latest/api_package.html

[3] http://dnf.readthedocs.org/en/latest/api_queries.html#dnf.query.Query.filter

[x] https://bugzilla.redhat.com/show_bug.cgi?id=1186689

***

### ~~Implement dnf repoquery `--tree` switch that takes no param (`--tree-*` functionality from repoquery [1])~~ [done]

Requirements:
- `yum install dnf repoquery`
- cloned dnf-plugins-core (`git clone https://github.com/rpm-software-management/dnf-plugins-core`)
- have github account

Tasks:
- [ ] fork repo [0] from github web API
- [ ] make this option valid only with `--whatrequires`, `--conflicts`, `--obsoletes`, `--requires` option
- [ ] recursively print indented formated relations from query
- [ ] compare result of `dnf repoquery --setopt=plugin_path=<path> --tree --requires ...` and `repoquery --tree-requires ...`, etc.
- [ ] commit (add "... (RhBug:1128425)" to message), push to your forked repo and make pull request

Reference:

[0] https://github.com/rpm-software-management/dnf-plugins-core

[1] http://linux.die.net/man/1/repoquery

[2] http://dnf.readthedocs.org/en/latest/api_package.html

[3] http://dnf.readthedocs.org/en/latest/api_queries.html#dnf.query.Query.filter

[x] https://bugzilla.redhat.com/show_bug.cgi?id=1128425

***

### ~~Add `random_sleep` option to dnf-automatic~~ [done]

Requirements:
- `yum remove dnf && yum install python-hawkey python-librepo python-libcomps`
- cloned dnf (`git clone https://github.com/rpm-software-management/dnf`)
- have github account

The option should have value in seconds wihin which range 0 .. <value> the dnf-automatic would sleep before an update

Tasks:
- [ ] allow parsing `random_sleep` option in dnf-automatic [1]
- [ ] add `randon_sleep = 0` option to `[commands]` section in etc/automatic.conf
- [ ] add to tests/automatic/test_main.py check for `randon_sleep` option (self.assertEqua;)
- [ ] execute random sleep before update execution
- [ ] document the option in docs [2]
- [ ] commit (add "... (RhBug:1213985)" to message)
- [ ] build dnf (`tito build --rpm --test`)
- [ ] `yum install <path_to_dnf> <path_to_dnf_automatic> <path_to_dnf-conf>`
- [ ] if ok, push to your forked repo and make pull request

Reference:

[1] https://github.com/rpm-software-management/dnf/blob/master/dnf/automatic/main.py

[2] https://github.com/rpm-software-management/dnf/blob/master/doc/automatic.rst

[x] https://bugzilla.redhat.com/show_bug.cgi?id=1213985

***

### ~~Implement `--srpm` dnf repoquery option [1]~~ [done]

Requirements:
- `yum install dnf repoquery`
- cloned dnf-plugins-core (`git clone https://github.com/rpm-software-management/dnf-plugins-core`)
- have github account

found packages should be replaced with their source packages

Tasks:
- [ ] add option to option parser (action="store_true")
- [ ] enable source repos when option is set [2]
- [ ] see the result of q (print(list(q)) and implement the transformation from packages to source packages (Package.sourcerpm [3] and put it into query.filter(nevra=...) [4]) there [5]
- [ ] see output of `repoquery --enablerepo=fedora-source pytalloc --source`, `repoquery --enablerepo=fedora-source pytalloc --requires` and `repoquery --srpm --enablerepo=fedora-source pytalloc --requires`
- [ ] commit (add "... (RhBug:1186382)" to message)

Reference:

[1] http://linux.die.net/man/1/repoquery

[2] https://github.com/rpm-software-management/dnf-plugins-core/blob/master/plugins/download.py#L88

[3] http://dnf.readthedocs.org/en/latest/api_package.html

[4] http://dnf.readthedocs.org/en/latest/api_queries.html#dnf.query.Query.filter

[5] https://github.com/rpm-software-management/dnf-plugins-core/blob/25fb681c9f419a4a52415f8f9d1055e9d5721596/plugins/repoquery.py#L242

[x] https://bugzilla.redhat.com/show_bug.cgi?id=1186382