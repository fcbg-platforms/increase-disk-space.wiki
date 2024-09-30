When releasing a new version of this GitHub action, make sure to also update the `latest` tag.

```
git push --delete origin latest
git tag -a latest -m "Latest released version"
git push --tags
```