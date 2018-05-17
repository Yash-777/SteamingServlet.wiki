You now know the basics of garbage collection and have observed the garbage collector in action on a sample application. In this section, you will learn about the garbage collectors available for Java and the command line switches you need to select them.

Common Heap Related Switches
There are many different command line switches that can be used with Java. This section describes some of the more commonly used switches that are also used in this OBE.

| Switch | Description |
| :--: | :-- |
| -Xms	| Sets the initial heap size for when the JVM starts. |
| -Xmx	| Sets the maximum heap size. |
| -Xmn	| Sets the size of the Young Generation. |
| -XX:PermSize	| Sets the starting size of the Permanent Generation. |
| -XX:MaxPermSize | Sets the maximum size of the Permanent Generation |

[Command Line Switches](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html)

To enable the Serial Collector use: `-XX:+UseSerialGC`
<br />
Here is a sample command line for starting the Java2Demo:
```cmd
java -Xmx12m -Xms3m -Xmn1m -XX:PermSize=20m -XX:MaxPermSize=20m
     -XX:+UseSerialGC -jar c:\javademos\demo\jfc\Java2D\Java2demo.jar
```

**setenv.bat**
```bat
REM Using CATALINA_BASE:   "D:\Yashwanth\Apache\apache-tomcat-7.0.37"
REM Using CATALINA_HOME:   "D:\Yashwanth\Apache\apache-tomcat-7.0.37"
REM Using CATALINA_TMPDIR: "D:\Yashwanth\Apache\apache-tomcat-7.0.37\temp"
REM Using JRE_HOME:        "C:\Program Files\Java\jdk1.6.0_45\jre"
REM Using CLASSPATH:       "D:\Yashwanth\Apache\apache-tomcat-7.0.37\bin\bootstrap.jar;..\tomcat-juli.jar"
set CATALINA_HOME = "D:\Yashwanth\Apache\apache-tomcat-7.0.37"

set "JRE_HOME=%ProgramFiles%\Java\jdk1.6.0_45\jre"
set "JAVA_HOME=%ProgramFiles%\Java\jdk1.6.0_45"

set JAVA_OPTS=%JAVA_OPTS% -Xms512m -Xmx1024m -XX:+DisableExplicitGC -XX:PermSize=128m -XX:MaxPermSize=512m
rem set JAVA_OPTS=%JAVA_OPTS% -Xms512m -Xmx1400m -XX:+DisableExplicitGC -XX:PermSize=256m -XX:MaxPermSize=512m
```

**catalina.bat**
```bat
rem Guess CATALINA_HOME if not defined
set "CURRENT_DIR=%cd%"

set "%CATALINA_HOME%" == "D:\Yashwanth\D Drive\Apache\apache-tomcat-7.0.37"

if not "%CATALINA_HOME%" == "" goto gotHome
set "CATALINA_HOME=%CURRENT_DIR%"
if exist "%CATALINA_HOME%\bin\catalina.bat" goto okHome
cd ..
```