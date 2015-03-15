### [Eclipse IDE](http://www.eclipse.org/)
#### Importing a downloaded archived release
Once you have downloaded a release (see [[instruction at beginning of AIMA3e Workspace Setup|AIMA3e Workspace Setup]]) you can import the AIMA3e-Java projects into your workspace as follows:
* Select the menu item `File->Import...`<br> 
* In the Import `Select` dialog, 
  select `General->Existing Projects into Workspace`:<br>
  [[images/eclipse_import_archive_existing.png]] <br>
* Hit the `Next >` button.
* In the `Import Projects` dialog select the `Select archive file:` radio button and `Browse...` to the .zip
  release file you previously downloaded from the project's website :<br> 
  [[images/eclipse_import_archive_projects.png]] <br> 
  The three projects, `aima-core`, `aima-gui`, and `aimax-osm` should be listed and be automatically selected (
  you can deselect `aima-all` as it is not required).
* Hit the `Finish` button. You should now be able to work with the AIMA3e projects in Eclipse.

### Using the GitHub repository directly
_Note:_ You will require a GitHub account for these steps to work correctly.
* Select the menu item `File->Import...`
* In the Import `Select` dialog, 
  select `Git->Projects from Git`:<br>
  [[images/eigp_1_select_projects_from_git.png]] <br>
* Hit the `Next >` button.
* In the `Select Repository Source` dialog select `Clone URI`:<br>
  [[images/eigp_2_select_respository_source.png]] <br>
* Hit the `Next >` button.
* In the `Source Git Repository` dialog enter the URI `https://github.com/ctjoreilly/aima-java.git` 
  for the project and your own GitHub `User:` name and `Password:`:<br>
  [[images/eigp_3_source_git_repository.png]] <br>
* Hit the `Next >` button.
* In the `Branch Selection` dialog only select the `AIMA3e` branch:<br>
  [[images/eigp_4_branch_selection.png]] <br>
* Hit the `Next >` button.
* In the `Local Destination` dialog enter the `Directory:` where you would like your local copy 
  of the AIMA-Java Git repository to be placed:<br>
  [[images/eigp_5_local_destination.png]] <br>
* Hit the `Next >` button.
* In the `Select a wizard to use for importing projects` select the `Import existing projects` dialog (_Note:_ this dialog may take a while to enable as it will be downloading a copy of the repository to your local drive):<br>
  [[images/eigp_6_select_a_wizard.png]]
* Hit the `Next >` button.
* In the `Import Projects` dialog:<br>
  [[images/eigp_7_import_projects.png]] <br>
  The three projects, `aima-core`, `aima-gui`, and `aimax-osm` should be listed and be automatically 
  selected (you can deselect `aima-all` as it is not required).
* Hit the `Finish` button. You should now be able to work with the AIMA3e projects in Eclipse.
