[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

Welcome to the awesome-productivity wiki!

# From Master to Main

The `Master` branch has been renamed `Main`. It should be relatively transparent but for any contributor with a local setup, here are the commands to update from master to main locally:

```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```