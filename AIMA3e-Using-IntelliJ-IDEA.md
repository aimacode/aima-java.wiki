### [IntelliJ IDEA](https://www.jetbrains.com/idea/)
_Note:_ You will require a GitHub account for these steps to work correctly.
* Select the menu item `VCS->Checkout from Version Control->GitHub`
* In the `Clone Repsitory` dialog enter the `Git Repository UTRL:` `https://github.com/ctjoreilly/aima-java.git` :<br>
  [[images/ighi_1_clone_respository.png]] <br>
* Hit the `Clone` button (you will need to wait a little bit while the repository is downloaded to your local drive).
* When the `Checkout From Version Dialog` pops up press `Yes`:<br>
  [[images/ighi_2_checkout_from_version_control.png]] <br>
* In the `Import Project` dialog select the `Import project from external model` radio button and select `Eclipse`: <br>
  [[images/ighi_3_import_project_from_external_model.png]] <br>
* Hit the `Next >` button.
* In the following `Import Project` dialog select options that suit your workspace: <br>
  [[images/ighi_4_select_eclipse_projects_directory.png]] <br>
* Hit the `Next >` button.
* In the following `Import Project1 dialog: <br>
  [[images/ighi_5_select_eclipse_projects_to_import.png]] <br>
  The three projects, `aima-core`, `aima-gui`, and `aimax-osm` should be listed and be automatically selected 
  (you can deselect `aima-all` as it is not required).
* Hit the `Next >` button.
* In the final `Import Project` dialog ensure you have selected at minimum a version of the JDK equal or greater than 1.7: <br>
  [[images/ighi_6_select_project_sdk.png]] <br>
* Hit the `Finish >` button. You should now be able to work with the AIMA3e projects in IntelliJ.