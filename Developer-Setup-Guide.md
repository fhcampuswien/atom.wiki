I'm gonna explain my dev-setup here. This is probably not the only possible setup, but simply the one I use.

## IDE

* Eclipse IDE for Java EE Developers --> http://www.eclipse.org/downloads
* Google Eclipse Plugin --> https://developers.google.com/eclipse/docs/download
* maven eclipse integration: m2eclipse --> http://www.eclipse.org/m2e/download
* git eclipse integration: egit --> http://www.eclipse.org/egit/download

## Manual Download Dependencies

### gwt-ent
https://code.google.com/p/gwt-ent/downloads --> gwtent2.0 RC1(GWT2.3).zip

mvn install:install-file -DgroupId=gwtent -DartifactId=gwtent -Dversion=2.0_RC1_GWT2.3 -DgeneratePom=true -Dfile=gwtent2.0_RC1(GWT2.3).jar" -Dpackaging=jar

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
run maven clean package on the top project "atom" to get a war file (inside atom-server/target) that you can deploy to an application server like tomcat

### for debugging
1. right click the "atom-server tomcat7 run -Ddev.launch" file in the root of the project "atom-server" and select debug as -> "atom-server tomcat7 run -Ddev"
2. right click on one of the launch files in the root of the project "atom-client" and select debug as -> the name of the file.
