Welcome to the Schnapseb wiki!


Schnapslet is the popular austrian card game Schnpasen as Java Applet.
The Applet can be started as application too.

Start Schnapslet Applet as Java Application
>`java.exe schnapslet`

Start Applet with Appletviewer
> `appletviewer.exe index.html`
![Appletviewer](https://github.com/heinrichelsigan/schnapslet/blob/master/schnapsen.png?raw=true)

Compile
>`javac.exe -Xlint:deprecation -Xlint:unchecked *.java`

Build jar file (be careful with that)
>`jar.exe cvf schnapsen.jar *.class *.java cardpics\*.gif`