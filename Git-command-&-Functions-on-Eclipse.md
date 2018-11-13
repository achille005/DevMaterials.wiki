### Reverting

1.
git checkout -- fileName.jsp //revert uncommitted changes
git checkout -- . //revert many uncommited changes

2.
git revert somepreveiouscommitid //and reverted committed
git -n revert somepreveiouscommitid //and reverted is uncommitted

or

use eclipse to "replace with previous version" //revert committed changes

3. 
git reset --hard somecommitid -- somepreveiouscommitid //revert all committed after that comitted id