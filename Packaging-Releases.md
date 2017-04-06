**IMPORTANT:**  Ensure that `SGW_DEBUG` is set to `false` before proceeding.

### Tag Release Version in Git
After all changes have been committed to `git`, tag the version of code in git:

```bash
# from the `trunk` directory
TAG=2.1.0
git tag -a $TAG -m "tagging release version $TAG"
git push origin $TAG
```

### Push Tag to SVN

```bash
# from the `root directory
# this is a validation step - feel free to skip if not needed
svn status

# push the tag
svn cp trunk tags/$TAG
svn --username=dimax ci -m "tagging version $TAG" tags/$TAG
```

### Promote Stable Version
Once the version has been verified, promote it to WordPress.org:

```bash
svn --username=dimax ci -m "upping stable version to $TAG" trunk
```
