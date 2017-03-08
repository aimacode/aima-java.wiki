### [IntelliJ IDEA](https://www.jetbrains.com/idea/)
_Note:_ You will require a GitHub account for these steps to work correctly.
* Select the menu item `VCS->Checkout from Version Control->GitHub`
* In the `Clone Repository` dialog enter the `Git Repository URL:` `https://github.com/aimacode/aima-java.git` :<br>
  [[images/ighi2_1_clone_repository.png]] <br>
* Hit the `Clone` button (you will need to wait a little bit while the repository is downloaded to your local drive).
* When the `Checkout From Version Dialog` pops up press `Yes`:<br>
  [[images/ighi2_2_checkout_from_version_control.png]] <br>
* In the `Import Project` dialog select the `Import project from external model` radio button and select `Eclipse`: <br>
  [[images/ighi2_3_import_project_from_external_model.png]] <br>
* Hit the `Next >` button.
* In the following `Import Project` dialog select options that suit your workspace: <br>
  [[images/ighi2_4_select_eclipse_projects_directory.png]] <br>
* Hit the `Next >` button.
* In the following `Import Project1 dialog`: <br>
  [[images/ighi2_5_select_eclipse_projects_to_import.png]] <br>
  The three projects, `aima-core`, `aima-gui`, and `aimax-osm` should be listed and be automatically selected 
  (you can deselect `aima-all` as it is not required).
* Hit the `Next >` button.
* In the final `Import Project` dialog ensure you have selected at minimum a version of the JDK equal or greater than **1.8**: <br>
  [[images/ighi2_6_select_project_sdk.png]] <br>
* Hit the `Finish >` button.
* Currently, the default branch is still AIMA3e. To switch to the AIMA4e branch, from the menu go to `VCS->Git->Branches...` and then select `origin/AIMA4e->Checkout as new local branch`: <br>
  [[images/ighi2_7_checkout_aima4e_remote_branch.png]] <br>
  [[images/ighi2_8_checkout_aima4e_remote_branch_name.png]] <br>
* The `core`, `extra`, `gui` directories may not appear in the Project tool window. To resolve this, close (`File->Close Project`) and then reopen the project.
  Upon reopening, you should receive a notification about an unlinked Gradle project in the Event Log. <br>
  [[images/ighi2_9_unlinked_gradle_notification.png]] <br>
  Click the `Import Gradle Project` link to bring up this dialog: <br>
  [[images/ighi2_10_import_gradle_project.png]] <br>
  Hit `OK` and then the project should refresh and show folders from the AIMA4e branch.
* A dialog to import Gradle Project data should appear. Leave everything selected (default) and hit `OK`: <br>
  [[images/ighi2_11_import_gradle_data.png]] <br>
  [[images/ighi2_12_remove_unused_imports.png]] <br>
* At this point, if you try to build the project through `Build->Build Project`, you may see errors similar to the picture below: <br>
  [[images/ighi2_13_build_project_error.png]] <br>
  Apparently, IntelliJ gets confused with the build settings in the default AIMA3e branch. One way to resolve this is to configure the project through Gradle.
* Select the menu item `View->Tool Windows->Gradle` which will bring up the Gradle tool window. Click on `Execute Gradle Task`: <br>
  [[images/ighi2_14_execute_gradle_task.png]] <br>
  [[images/ighi2_15_run_gradle_task.png]] <br>
* Type `build` in the Gradle command line (`gradle build`) and then hit `OK`. You should see the build process execute and succeed: <br>
  [[images/ighi2_16_gradle_build_suceeded.png]] <br>
  Building the project from the menu item `Build->Build Project` from this point onwards should also succeed.
* You should now be able to work with the AIMA4e projects in IntelliJ. Try to run the `AIMADemoApp` through `aima-java/gui/src/main/java/aima.gui/app/AIMADemoApp.java`.
