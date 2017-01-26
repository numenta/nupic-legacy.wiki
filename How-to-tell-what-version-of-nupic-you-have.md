```bash
python -c 'import pkg_resources;n=pkg_resources.get_distribution("nupic");b=pkg_resources.get_distribution("nupic.bindings");print n.project_name, n.version;print b.project_name, b.version'
```

This should print something like this:

```
nupic 0.5.7
nupic.bindings 0.4.13
```