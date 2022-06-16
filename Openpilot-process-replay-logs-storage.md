DRAFT

Openpilot allows recording custom fork process replay reference logs (https://github.com/commaai/openpilot/blob/master/selfdrive/test/process_replay/README.md)

This guide is for setting up git lfs backend repo to store openpilot models and process replay logs (and to avoid github lfs quota limits).

- Create new git repo on Gitlab for lfs backend (eg openpilot-lfs)
- Add upstream repo, fetch lfs objects and push them to your own lfs backend repo

```
# add upstream repo
git remote add upstream https://github.com/commaai/openpilot

# fetch lfs objects from upstream
git fetch upstream
git lfs install
git lfs fetch --all upstream

# switch lfs backend
git config -f .lfsconfig lfs.url https://gitlab.com/martinlillepuu/openpilot-lfs.git/info/lfs
git config -f .lfsconfig lfs.pushurl ssh://git@gitlab.com/martinlillepuu/openpilot-lfs.git
git lfs update

# push lfs objects to your own backend repo
git lfs push
```

### Scripts

git-lfs-mlp.sh
```
git config -f .lfsconfig lfs.url https://gitlab.com/martinlillepuu/openpilot-lfs.git/info/lfs
git config -f .lfsconfig lfs.pushurl ssh://git@gitlab.com/martinlillepuu/openpilot-lfs.git
git lfs update
```

git-lfs-upstream.sh
```
git config -f .lfsconfig lfs.url https://gitlab.com/commaai/openpilot-lfs.git/info/lfs
git config -f .lfsconfig lfs.pushurl ssh://git@gitlab.com/commaai/openpilot-lfs.git
git lfs update
git lfs fetch --all upstream
```

update-ref-commit.sh
```
ref_commit=$(git rev-parse HEAD)
  
echo -n $ref_commit > selfdrive/test/process_replay/ref_commit
```

References:

https://www.atlassian.com/git/tutorials/git-lfs#creating-new-repository