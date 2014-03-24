cvu is highly scriptable.

The python shell located in the program is able to access all of the program's internals, as are any scripts. You can run any script in the shell by running `script('/path/to/script/filename.txt')` in the shell, or by passing the script as a command line argument `./run --script /path/to/script.txt.`

Keep in mind that in the shell environment, the default working directory is `/path/to/cvu/cvu` (which allows SUBJECTS_DIR to sometimes be listed as `.`).


Scripts operate by directly accessing the program internals in python. As such, there's very little security. Incorrectly written scripts will usually just dump their output to the console.

It is impossible to detail the entire program's internals. To do advanced scripting you should often look at the source code. However, before that, it can be useful to look at the integration tests in `/path/to/cvu/tests/` which make use of the scripting feature. All the integration tests are meant to be run as command line argument scripts to the cvu. Many common operations (e.g., those that you might wish to do in batches) are tested somewhere in the integration tests.

### Design

cvu has a GUI object that encompasses the entire program. The `CvuGUI` object directly holds the shell, and typing `self` in the shell returns the GUI.

The GUI is comprised primarily of several `viewports` and a `controller`. The viewports specifically refer to the visualizations shown when the program is first opened. All of the data is actually stored in the controller. Specifically, the controller is a data structure that holds references to all of the datasets being currently shown, and the windows (with viewports) that are displaying them. When the program starts there is only one dataset, called `sample data`. However, you can add additional windows showing more datasets (to see an overview of the data currently held in the controller, click on `Manage views`).

To access the sample dataset (more precisely, the dataset shown in the GUI when the program starts) in a script, you can do `self.controller.ds_orig` (this is true even if you change its name from `sample data` to something else. Almost every one of my integration testing scripts does this. To access any other dataset, you need to know its name; other datasets are accessed as `self.controller.ds_instances[name]`.


Many of the scripts in the integration tests simulate as much as possible of menu interactions. However, when writing scripts, it is usually possible to bypass the menu interactions and make calls to the controller and the datasets directly (it should almost never be necessary to access the viewports that those datasets use from the controller).

Here is a brief API of some common interactions, but for more check the integration tests.

[this section is not done]