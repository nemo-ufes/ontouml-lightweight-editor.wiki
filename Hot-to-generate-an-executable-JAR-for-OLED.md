Follow the steps:

1. Change the attribute OLED_VERSION in Main.java to point to the version you're building.<br />
**ex:** String OLED_VERSION = "0.9.32";

2. Change the attribute OLED_COMPILATION_DATE in Main.java to point to the date where you are building the application.<br />
   **ex:** String OLED_COMPILATION_DATE = "Jul 01 2014"
   
3. Change the attribute USE_LOG_FILE in Main.java to tell whether or not are you going to use the log file.
   In this case, change the attribute to true.<br />
   **ex:** boolean USE_LOG_FILE = true;
   
4. Double click on Main.java, go to Export -> Runnable Jar. <br />
   Choose to package the libraries instead of extract them. Also, you do not need to generate a ANT build script.<br />
   Rename the jar name to "oled"+OLED_VERSION_".jar, where OLED_VERSION is your build version.
   
5. After generating the jar, open it with WinRAR/Unzip and delete the swt.jar and swt2.jar files on the root of the jar, they are among the other libraries. <br />
   This is due to the fact that these swt jars are specifics of Winx64 platform and we used it only in the development process. We don't need it at runtime.
   
6. Double click on the jar file created or type in a console java -jar oled+OLED_VERSION+.jar to execute OLED application.