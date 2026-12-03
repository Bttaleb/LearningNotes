## #1 Initialize & commit
```cpp
// move into existing dir
cd /Users/basseltaleb/Desktop/Projects/GitHub/ticktrade
// initialize repo (set default branch to 'main')
git init -b main
// stage all existing files in folder
git add .
// save first snapshot
git commit -m "Initial commit"
```

## #2 set up GitHub actions workflow
Github actions are automated scripts that GitHub runs on its own servers when something happens in the repo.
- checking every pull request before it can merge into main
The parts:
- workflow: [[YAML]] file
Check what versio