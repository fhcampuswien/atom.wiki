I'm gonna explain my dev-setup here. This is probably not the only possible setup, but simply the one I use.

## IDE

* Eclipse IDE for Java EE Developers --> http://www.eclipse.org/downloads
* Google Eclipse Plugin --> https://developers.google.com/eclipse/docs/download
* maven eclipse integration: m2eclipse --> http://www.eclipse.org/m2e/download
* git eclipse integration: egit --> http://www.eclipse.org/egit/download

## Manual Download Dependencies

### properitary database driver, in my case Microsoft SQL
http://www.microsoft.com/de-at/download/details.aspx?id=11774 --> sqljdbc_4.0.2206.100_enu.tar.gz

mvn install:install-file -DgroupId=com.microsoft.sqlserver.jdbc -DartifactId=sqljdbc4 -Dversion=4.0.2206.100 -DgeneratePom=true -Dfile="/home/kaefert/Development/libs/sqljdbc_4.0/enu/sqljdbc4.jar" -Dpackaging=jar


## Step by Step

1. Setup eclipse with all the plugins listed on top of this page
2. Register at github and fork this repository
3. Open the GIT-Perspective in eclipse
4. Clone your github fork into a local repository with the path .../your-workspace/atom/ where the folder atom needs to be empty to start with.
5. Switch into the JEE view, right click into the project explorer, select import -> import
6. Import existing projects into workspace and check "Search for nested projects"
7. Add your modifications ;) -> to define your data structure add subclasses to DomainObject or FeaturedObject inside of the atom-domain project.

### for deploying
run maven clean install on the top project "atom" to get a war file (inside atom-server/target) that you can deploy to an application server like tomcat

### for debugging

In the root of the parent project "atom" there are 2 launch config files:

1. Debug "atom-server tomcat7 run -Ddev.launch"
2. Run "atom-client superdev codeserver.launch"
3. Open https://localhost:8843 in a chrome instance started with the command line switch --allow-running-insecure-content
