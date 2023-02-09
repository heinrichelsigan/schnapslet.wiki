Welcome to the Schnapseb wiki!

Schnapslet is the popular austrian card game Schnpasen as Java Applet.
The Applet can be started as application too.

[Schnapsen java.awt.Applet (year 2000)](https://youtu.be/7Fw7-R2quvE)

Start Schnapslet Applet as Java Application
>`set CLASSPATH="c:\Program Files\Java\jdk-18.0.2\lib"`

>`java -cp %CLASSPATH%;.\;.\at\area23 schnapslet`

![run_java_classic_application](https://github.com/heinrichelsigan/schnapslet/blob/master/cardpics/2023-02-09_java_awt_Applet_schnapslet_2000.gif?raw=true)

Compile
>`set MYCLASSPATH=%CLASSPATH%;.\;.\at\area23\;`

>`javac.exe -classpath %MYCLASSPATH% -Xlint:unchecked -Xlint:deprecation at\area23\*.java`

![make_java_classic02](https://user-images.githubusercontent.com/16463104/182265310-dee8c191-1639-4470-8542-deb64b60a331.png)

>`javac.exe -classpath %MYCLASSPATH% -Xlint:unchecked -Xlint:deprecation at\area23\schanpslet\*.java`

![make_java_classic01](https://user-images.githubusercontent.com/16463104/182265307-4052a727-7036-4a45-8b5d-5a083a62d41b.png)


Build jar file (be careful with that)
>`jar.exe cvf schnapsen.jar *.class at\area23\schanpslet\*.class at\area23\*.class at\area23\schanpslet\*.java at\area23\*.java *.java cardpics\*.gif`

![make_jar_classic03](https://user-images.githubusercontent.com/16463104/182265575-4f889cf6-fc31-49cc-9e7a-50ca277538ac.png)

