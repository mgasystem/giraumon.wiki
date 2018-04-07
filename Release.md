# Release a new version

**DEPRECATED now use setuptools_scm**

To release version we use [bumpr](https://github.com/noirbizarre/bumpr)

# Prepare the release

Edit the CHANGELOG.rst and add each features availables in the next version

# Time to release

To release a minor version 

```bash
bumpr
```

To release e major version

```bash
bumpr -M
```

Use **-d** to execute a dry run

