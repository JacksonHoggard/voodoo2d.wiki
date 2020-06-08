This page teaches you how to build the Voodoo2D game engine into a JAR file that can be used in other projects.

### Steps
1. If you have already cloned and set up the project, you can skip this step. If not, follow the steps [here](https://github.com/CremBluRay/voodoo2d/wiki/Cloning-Voodoo2D) to setup the project.

2. Click on the dropdown next to the play button in the toolbar and click edit configurations.

3. In the pop up window, ensure that "Main" is selected on the left.

4. At the bottom of the window, there is a list of build objectives to complete before launch. This should be empty. Click the plus to the right of the build box and click "Run Maven Goal"

5. In the "Command line" box, add "clean install" without the quotes.

6. Click apply and OK and run the program so that it builds the project.

7. In the "target/" directory, you should see two new jar files. The file named "voodoo2d-1.0-SNAPSHOT.jar" (or something similar) is the build with all the dependencies included.