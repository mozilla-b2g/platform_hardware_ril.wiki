####  Branch Status
* __master__ - Being used for emulator-kk.
* __b2g-ril_v7__ - Being used for emulator-ics.
* __b2g-jellybean__ - Being used for emulator-jb (__NOT BEING MAINTAINED__).
* <del>__b2g-kitkat__ - Not being used now (__NOT BEING MAINTAINED__).</del>
* __b2g-lollipop-mr1__ - A new branch is going to be created and used for emualtor-l (__Porting stage__).

#### How to maintain branches
* __Porting__ - When we are trying porting a new android version, we will merge mozilla's changes from latest branch to the new branch. Once finish porting (at least system can be booted up successfully and basic function is worked), we can start adding new feature or fixing bug on the new branch.
* __Developing feature/Bug fixing__ - Please send individual pull request to the branch that you want to land. New changes will not be merged automatically among branches.