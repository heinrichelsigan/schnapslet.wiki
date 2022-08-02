Welcome to the Schnapseb wiki!


Schnapslet is the popular austrian card game Schnpasen as Java Applet.
The Applet can be started as application too.

Start Schnapslet Applet as Java Application
>`set CLASSPATH="c:\Program Files\Java\jdk-18.0.2\lib"`

>`java -cp %CLASSPATH%;.\;.\at\area23 schnapslet`

![run_java_classic_application](https://user-images.githubusercontent.com/16463104/182265985-c9039cf0-7fad-4ed5-a0c5-185c65bcc81f.png)

Compile
>`set MYCLASSPATH=%CLASSPATH%;.\;.\at\area23\;`

>`javac.exe -classpath %MYCLASSPATH% -Xlint:unchecked -Xlint:deprecation at\area23\*.java`

![make_java_classic02](https://user-images.githubusercontent.com/16463104/182265310-dee8c191-1639-4470-8542-deb64b60a331.png)

>`javac.exe -classpath %MYCLASSPATH% -Xlint:unchecked -Xlint:deprecation at\area23\schanpslet\*.java`

![make_java_classic01](https://user-images.githubusercontent.com/16463104/182265307-4052a727-7036-4a45-8b5d-5a083a62d41b.png)


Build jar file (be careful with that)
>`jar.exe cvf schnapsen.jar *.class at\area23\schanpslet\*.class at\area23\*.class at\area23\schanpslet\*.java at\area23\*.java *.java cardpics\*.gif`

![make_jar_classic03](https://user-images.githubusercontent.com/16463104/182265575-4f889cf6-fc31-49cc-9e7a-50ca277538ac.png)

