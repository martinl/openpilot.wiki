DRAFT

Openpilot allows recording process replay reference logs for master-based custom forks (https://github.com/commaai/openpilot/blob/master/selfdrive/test/process_replay/README.md)

This guide is for setting up git lfs backend repo to store openpilot models and process replay logs (and to avoid github lfs quota limits).

- Create new git repo on gitlab for lfs storage backend (eg openpilot-lfs) and set up access using ssh key
- Add upstream repo, fetch lfs objects and push them to your own lfs backend repo

```
# add upstream repo
git remote add upstream https://github.com/commaai/openpilot

# fetch lfs objects referenced by upstream master branch
git fetch upstream
git lfs install
git lfs fetch upstream master

# switch lfs backend
git config -f .lfsconfig lfs.url https://gitlab.com/martinlillepuu/openpilot-lfs.git/info/lfs
git config -f .lfsconfig lfs.pushurl ssh://git@gitlab.com/martinlillepuu/openpilot-lfs.git
git lfs update

# push lfs objects to your own backend repo
git lfs push origin subaru-community-c2-2022-06-16

# add process replay logs to git lfs tracking
git lfs track "*.bz2"
git commit -am 'Update git lfs config'
```

Run process replay tests (only works on Ubuntu)
```
scons -i
./selfdrive/test/process_replay/test_processes.py
../update-ref-commit.sh
# add process replay logs to git
git add -f selfdrive/test/process_replay/fakedata/*.bz2

# for c2 branches use
# ./selfdrive/test/process_replay/update_refs.py --no-upload
# git add -f selfdrive/test/process_replay/*.bz2

# check git lfs
git lfs status
# commit and push
git commit -am 'Add process replay reference logs'
git push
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