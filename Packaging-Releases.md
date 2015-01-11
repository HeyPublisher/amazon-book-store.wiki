Development management occurs within `git` while deployment to [WordPress Plugins Directory](https://wordpress.org/plugins/) is via `svn`.

To deploy to WordPress Plugins Directory (where `VERSION_NUMBER` is tag, like: `2.1.0`:

1. **IMPORTANT:**  Ensure that `SGW_DEBUG` is set to `false` before proceeding.
2. Deploy the tagged version:

        svn cp trunk tags/VERSION_NUMBER
        svn ci -m "tagging version VERSION_NUMBER" tags/VERSION_NUMBER

3. Once version is available on website, push to trunk to change the stable tag:

        svn ci -m "upping stable tag to version VERSION_NUMBER" trunk