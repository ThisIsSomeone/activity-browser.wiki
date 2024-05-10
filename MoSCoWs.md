Depending on how the project evolves, some points may be subject to change

### Global MoSCoW

MUST HAVE - must ALL be present for the project to be called a success
- Proof-of-concept (dummy program / evidence based on pilot project) of collaborative version AB with user locking using either Brightway 2.5 or the current AB version (dependent on Brightway 2)
  - Creation of collaborative server with e.g. Flask
  - A user can lock a project/activity to work on it, after which other users can see the results
- (Investigation into) general smaller improvements to software (a smaller task)
- Documentation of our work, i.e.: docstrings, comments and (automated) tests

SHOULD HAVE - can be as important as must haves, but less crucial within this timeframe
- Draft implementation of collaborative version AB
- Make general improvements to user interface based on existing issues brought up by users

COULD HAVE - desirable but not necessary, can improve user experience time-permitting
- Finished implementation of collaborative version AB
- Real-time collaboration on projects with Websockets
- In-built tutorial

WON’T HAVE (this time) - agreed as least-critical, lowest-payback items, or not feasible at this time
- Web-based GUI
- Web assembler

### MoSCoW - AB installer
MUST HAVE  - Must ALL be present for the project to be called a success
- As a user, I want to easily install the AB in the default Conda location, so that I can quickly set up the environment.
- As a user, I want to run the AB using the exe file, so that I can execute it effortlessly.
- As a user, I want to uninstall the AB, excluding the Conda environment, so that I can cleanly remove it from my system when necessary.
- As a user, I want the Conda environment to be removed automatically during uninstallation to ensure clean removal of all components.
- As a user, I want a comprehensive guide that explains how to modify the installer and its usage effectively.
- As a user, I want the option to install using a tarball package for flexibility and compatibility with different system configurations.
- As a user, I want an installer that seamlessly integrates updates for the AB software, ensuring smooth and efficient installation of new versions.
- UPDATER

SHOULD HAVE - Can be as important as must haves, but less crucial within this timeframe
- As a user, I want a visually appealing icon for the executable to improve user interface aesthetics and usability.
- As a user, I want informative status messages displayed during the execution of executable files within the complete installer for better understanding and progress tracking.
- COULD HAVE - Desirable but not necessary, can improve user experience time-permitting
- As a user, I want the installer GUI to be updated to include customizable options, incorporate our logo, and enhance overall user experience.

WONT HAVE - agreed as least-critical, lowest-payback items, or not appropriate at this time
- As a user, I want the ability to remotely download a Conda environment to streamline the setup process across multiple devices.
