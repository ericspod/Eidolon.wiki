Eidolon loads scripts to execute external Python code within its internal environment.
This is used in the tutorials, tests, and to load projects which are simply script files with the same name as the directory they live in.
The console window in the Eidolon UI implements the same interface in an interactive mode, allowing the user to access the code and data structures of the framework at runtime. 
The environment is the same for both in that the same variables are present, although users do not need to import the eidolon module in the console.

### Variables

Special variables are present in the environment of both console and scripts which link to internal objects:

 * **mgr**: refers to the `SceneManager` object for the running system
 * **win**: refers to the `VisualizerWindow` object providing the main GUI window

Variables declared on the command line are also present in the environment. 
The command line argument to use has the form `--var NAME,VALUE` which will inject a variable `NAME` into the local variable dictionary with value `Value`.
If `NAME` is not a valid Python identifier it won't be usable as a variable although it will still appear in `locals()`. 

Variables declared on the command line or declared in scripts persist from one script to the next.
If multiple scripts are specified on the command line they are executed in the order they are given, so this permits on script to setup variables to be accessed in the next.  

### Coding Behaviour

Given these facilities, any coding task possible in the source of the platform can be done in scripts or in the console.
Learning what is possible is best done by reading the Doxygen docs, wiki pages on the code, and the source code itself, but in short anything is possible through scripts or console.

