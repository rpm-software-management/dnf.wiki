Hard requirements:
* do not expose the yumbase object at all (not even through a conduit)
* way for the plugin to specify which metadata types it is interested (so 'dnf makecache' knows what to prepare in advance)

Soft requirements:
* consider introducing a better plugin interface (derived from a common class with default attributes)
** smart plugin discovery through, e.g. along the lines of https://gist.github.com/f7bc9b51e7b7d796b025