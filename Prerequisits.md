## Under GitHub

- Create a GitHub account if not done.
- Fork B4D.

## On your computer
### Install Eclipse

- The bot use java and Maven. Le bot est développé en java et utilise Maven. It is therefore recommended to use [Ecplise](https://www.eclipse.org/downloads/) as IDE.

### Install the B4D workspace under Eclipse

- Create a B4D where ever you want. This repertory will contains the projet files.
- Create a new Git Repository under the project repertory (New > Other > Git > Git Repository).
- Set the remote repo by completing the name and the URI (Pull... > New Remote) then Finish.
- Download the dev branch by selecting 'dev' in the Reference field, then Finish.
- Install the dev branch (Branches > Remote Tracking > dev (double click))
- Import the project in Eclipse (Import > Existing Project Into Workspace)
- Use a 32-bit jvm (Build Path > Configure Build Path > Add Library).

### Install the jpcap library for maven

- Run > Run Configurations > Maven Build (double click)
- Set the following fields : 

Base directory : `${project_loc:B4D}`

Goals : `install:install-file -Dfile=${basedir}/src/main/resources/net.sourceforge.jpcap-0.01.16.jar -DgroupId=net.sourceforge.jpcap -DartifactId=local -Dversion=0.01.16 -Dpackaging=jar`

- Run

### Compile the projet

- Run > Run Configurations > Maven Build (double clique)
- Set the following fields : 

Base directory : `${project_loc:B4D}`

Goals : `package`

- Run

***

Now that everything is ready, you can code and [create your first program](https://github.com/LucBerge/B4D/wiki/Create-a-program).