### Short-term goals (F23 release)

##### improving DNF developing & maintaining process
* Jenkins mock builds on PR and provide built RPM
* log librepo debug data to easier separate reported connection issues

##### next generation packaging features (weak deps full support)
* add weak dep filter tags (suggest, recommend, enhance, supplement) to hawkey.Query
* add `--whatsuggests`, `--whatrecommends`, `--whatenhances`, `--whatsupplements` repoquery options
* add `soft_deps=Bool` configuration option

##### DNF missing features from yum
* parallel metadata downloads (depends on librepo)
* print more descriptive dependency errors

##### Adoption of DNF in Fedora infrastructure
* cooperate with release engineers (pungi, ...)
* port the rest of yum based tools / plugins


### Mid-term - long-term goal
##### Move core of DNF to C
* redesign DNF (configuration loading, get rid of BaseCli, ...)
* hawkey to libhif integration
* create python libhif bindings
* use libhif from DNF (Sack loading, RPM transaction)
* log are transaction from libhif (Swdb)