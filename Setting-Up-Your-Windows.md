### Overview
* This section provides a comprehensive guide to setting up a Windows development environment for Java, Spring Boot, React, Node.js, Gradle, GIT and Postman software. We'll cover installations and configurations using command-line tools, as well as popular Integrated Development Environments (IDEs) like Eclipse, Visual Studio Code, and IntelliJ.

### Download And Install Java

* Java development kit (JDK) provides all the tools necessary to write, compile, debug, and run Java applications. 
* It includes the JRE (Java Runtime Environment), a compiler (javac), and other development tools.
* Download the Windows 64-bit zip in Chrome by click the link [openJDK](https://jdk.java.net/archive/)
* Click the link to download directly [openJDK windows 64-bit zip](https://download.java.net/java/GA/jdk22.0.2/c9ecb94cd31b495da20a27d4581645e8/9/GPL/openjdk-22.0.2_windows-x64_bin.zip)

<img src="https://github.com/user-attachments/assets/451f572e-6ce4-4995-a43c-6e47dedd6bb7"  style="border:1px outset black;" alt="drawing" width="800" />

* Open the Download folder
* Right click the Java zip download and select Extract All...

<img src="https://github.com/user-attachments/assets/818cb0a7-e1d9-4380-ae68-8f5784c8fc43" alt="drawing" width="800" />

* Copy the folder above to the directory below
* It should have the structure below 

<img src="https://github.com/user-attachments/assets/f25d2322-6965-4eb7-8e62-e4092caa2a24" alt="drawing" width="800" />

* In the bottom menu search System settings
* In the pop-up click the `Environment Variables...` button

<img src="https://github.com/user-attachments/assets/77434b0a-9e9a-4a97-96e6-ffc7a3fa2fb1" alt="drawing" width="800" />

* Click on the new button on the pop-up dialog
* Add the variable name `JAVA_HOME`
* Add the variable value, please replace with your path to the JDK home directory `C:\Users\morri\jdk-22.0.1`
* This is the base folder it contains the bin

<img src="https://github.com/user-attachments/assets/461356ed-f1de-4c72-a5dc-f4c4ef09ba4f" alt="drawing" width="800" />

* Select the `path` variable
* Click the Edit button
* Add the variable value, please replace with your path to the bin `C:\Users\morri\jdk-22.0.1\bin`
* It is important we add the bin folder

<img src="https://github.com/user-attachments/assets/2b945c38-1494-43b2-b2df-f5cde1e5e0f0" alt="drawing" width="800" />

* If Java is working correctly, the following commands will work and show a similiar response to the screenshot below
* In Command Prompt type `echo %JAVA_HOME%` and press Enter, this will display the path to your Java parent directory
* In Command Prompt type `echo %PATH%` and press Enter, this will display the Java bin folder added
* In Command Prompt type `java -version` and press Enter, this will display the Java version you are running
* In Command Prompt type `javac -version` and press Enter, this will display the Java compiler version you are running

<img src="https://github.com/user-attachments/assets/a4604331-eb60-48f7-a448-b2f33bd5f506" alt="drawing" width="800" />

* If Java is working correctly, the following commands will work and show a similiar response to the screenshot below
* In PowerShell type `echo $env:JAVA_HOME` and press Enter, this will display the path to your Java parent directory
* In PowerShell type `echo $env:PATH` and press Enter, this will display the Java bin folder added
* In PowerShell type `java -version` and press Enter, this will display the Java version you are running
* In PowerShell type `javac -version` and press Enter, this will display the Java compiler version you are running

<img src="https://github.com/user-attachments/assets/8838237d-f9c8-4310-8803-507dbe2e09e3" alt="drawing" width="800" />


### Download And Install Gradle

* Gradle is an open-source build automation tool used for multi-language software development. 
* It automates tasks like compiling code, running tests, packaging applications (e.g., into JAR or WAR files), and deploying them.
* Click the link and download [Gradle v8.8](https://gradle.org/releases/) and click the binary only link
* Clink the link to download directly [Gradle v8.8 binary only](https://gradle.org/next-steps/?version=8.8&format=bin)

<img src="https://github.com/user-attachments/assets/798f96a7-1a7d-42a0-9439-6a43b5040e1c" alt="drawing" width="800" />

* Open the Download folder
* Right click the Gradle zip download and select Extract All...

<img src="https://github.com/user-attachments/assets/5fa4a888-b0c2-4cc7-9a65-9f9538bfdbf1" alt="drawing" width="800" />

* Copy the folder above to the directory below, your user directory
* It should have the structure below 
* rename the gradle folder `.gradle`
* the bin is under the base folder

<img src="https://github.com/user-attachments/assets/3da207cb-756e-4bf5-823e-62081f192194" alt="drawing" width="800" />

* Click on the new button on the pop-up dialog
* Add the variable name `GRADLE_HOME`
* Add the variable value `C:\Users\morri\.gradle`
* This is the base folder it contains the bin

<img src="https://github.com/user-attachments/assets/130e66b0-08d2-45b7-a40a-5421b720b3ca" alt="drawing" width="800" />

* Click on the new button on the pop-up dialog
* Add the variable name `GRADLE_USER_HOME`
* Add the variable value `C:\Users\morri\.gradle`
* This is the base folder it contains the bin

<img src="https://github.com/user-attachments/assets/2a100c34-04bf-41c6-a61b-65296f81781c" alt="drawing" width="800" />

* Select the `path` variable
* Click the Edit button
* Add the variable value `C:\Users\morri\.gradle\bin`
* It is important we add the bin folder

<img src="https://github.com/user-attachments/assets/2e1d2f73-fdf7-4581-a46f-48508b4dc94d" alt="drawing" width="800" />

*  If Gradle is working correctly, the following commands will work and show a similiar response to the screenshot below
* In Command Prompt type `echo %GRADLE_HOME%` and press Enter,  this will display the path to your Gradle parent directory
* In Command Prompt type `echo %GRADLE_USER_HOME%` and press Enter, this will display the path to your Gradle parent directory
* In Command Prompt type `echo %PATH%` and press Enter, this will display the Gradle bin folder added
* In Command Prompt type `gradle -v` and press Enter,  this will display the Gradle version you are running

<img src="https://github.com/user-attachments/assets/8e56feac-bf52-45d7-9b73-0e9fff3fc4ae" alt="drawing" width="800" />

*  If Gradle is working correctly, the following commands will work and show a similiar response to the screenshot below
* In PowerShell type `echo $env:GRADLE_HOME` and press Enter,  this will display the path to your Gradle parent directory
* In PowerShell type `echo $env:GRADLE_USER_HOME` and press Enter, this will display the path to your Gradle parent directory
* In PowerShell type `echo $env:PATH` and press Enter, this will display the Gradle bin folder added
* In PowerShell type `gradle -v` and press Enter,  this will display the Gradle version you are running

<img src="https://github.com/user-attachments/assets/473a447e-b5d7-472e-8d94-ff344cbaf9fc" alt="drawing" width="800" />

### Verify Java And Gradle

* We will follow the Gradle Guide [Building Java Applications Sample](https://docs.gradle.org/current/samples/sample_building_java_applications.html)
* In Command Prompt create directory by typing `mkdir git\java-gradle-demo` and press Enter
* In Command Prompt change directory by typing `cd git\java-gradle-demo` and press Enter
* In Command Prompt type `gradle init` and press Enter
* Below you will be presented with a set of questions and the responses to verify our Java Gradle setup
```
Select type of build to generate:
  1: Application
  2: Library
  3: Gradle plugin
  4: Basic (build structure only)
Enter selection (default: Application) [1..4] 1

Select implementation language:
  1: Java
  2: Kotlin
  3: Groovy
  4: Scala
  5: C++
  6: Swift
Enter selection (default: Java) [1..6] 1

Enter target Java version (min: 7, default: 21): 22

Project name (default: java-gradle-demo):

Select application structure:
  1: Single application project
  2: Application and library project
Enter selection (default: Single application project) [1..2] 1

Select build script DSL:
  1: Kotlin
  2: Groovy
Enter selection (default: Kotlin) [1..2] 2

Select test framework:
  1: JUnit 4
  2: TestNG
  3: Spock
  4: JUnit Jupiter
Enter selection (default: JUnit Jupiter) [1..4] 4
```
<img src="https://github.com/user-attachments/assets/6a658c0e-fd96-49e8-8551-7df233d13471" alt="drawing" width="800" />

* In PowerShell type `cd git\java-gradle-demo' and press Enter
* In PowerShell type `gradle run' and press Enter
* In PowerShell we  can see the message 'Hello World!`
<img src="https://github.com/user-attachments/assets/8d9745ac-2d4b-4a4d-b888-47bb760d0692" alt="drawing" width="800" />


### Download And Install Eclipse

* Eclipse is a widely used, open-source IDE primarily for Java development, providing tools for coding, compiling, debugging, and managing software projects.
* In your browser enter the following URL https://www.eclipse.org/downloads/packages/installer
* Click the link Windows x86_64 to go to the download page for Windows x86_64

<img src="https://github.com/user-attachments/assets/ad35fab2-b00f-4933-b507-6a2054adddbd" alt="drawing" width="800" />


* Click the Download button

<img src="https://github.com/user-attachments/assets/0dd86603-889e-409b-b789-8661e7d38556" alt="drawing" width="800" />

* Double click the Eclipse icon in the Download folder, eclipse-inst-jre-win64
* Click the Eclipse IDE for Enterprise Java and Web Developers

<img src="https://github.com/user-attachments/assets/82560024-b48d-4f36-bac2-342e5a49f28c" alt="drawing" width="800" />

* Click the install button

<img src="https://github.com/user-attachments/assets/3af6d1ce-a987-4414-a9c8-f79f12118836c" alt="drawing" width="800" />

* Click the eclipse icon in the folder you save to above

<img src="https://github.com/user-attachments/assets/47f4d370-f8c1-4187-b24e-5c87d3284901" alt="drawing" width="800" />

* Below we have created the workspace to import our java-gradle-demo project above

<img src="https://github.com/user-attachments/assets/9cbe279e-ded5-427f-8cda-83bbaef462fc" alt="drawing" width="800" />

### Download And Install Intellij

*  IntelliJ IDEA is a powerful and intelligent IDE primarily used for Java and Kotlin development, offering advanced features like smart code completion, refactoring, and debugging to enhance developer productivity across various programming languages and frameworks.
* In your browser enter the following URL https://www.jetbrains.com/idea/download/?section=windows
* Select your operating system and click
 
<img src="https://github.com/user-attachments/assets/9b2694d0-16ae-40d8-b603-871c2dee1976" alt="drawing" width="800" />

* Scroll to the bottom of the page for the community edition, the free version
* Click the download button

<img src="https://github.com/user-attachments/assets/8e963070-f240-4855-95d3-c2731a8a1540" alt="drawing" width="800" />

* Double click the Intellij icon in the Download folder, to extract

<img src="https://github.com/user-attachments/assets/ce8f03a3-ccc3-47de-b0c3-32986c7d4696" alt="drawing" width="800" />

* In the extracted folder click the idea64 icon to open Intellij

<img src="https://github.com/user-attachments/assets/08ca803e-331f-44b7-b54b-fb80d3d93e0f" alt="drawing" width="800" />

* Below we can see the IDE Intellij

<img src="https://github.com/user-attachments/assets/cfd45154-7570-4803-92dc-979ce5cc88e1" alt="drawing" width="800" />

### Download And Install Lombok

*  Lombok is a Java library that uses annotations to automatically generate common, repetitive code such as getters, setters, constructors, equals(), hashCode(), and toString() methods during compilation, leading to cleaner and more concise source code.
* In your browser enter the following URL https://projectlombok.org/download
* Click the Download button

<img src="https://github.com/user-attachments/assets/70e591a9-aa4f-45d1-a239-5a4a17696268" alt="drawing" width="800" />

* Open PowerShell or Command Prompt and run the following command, to run and install Lombok
* In PowerShell or Command Prompt type java -jar lombok.jar to start the installation wizard

<img src="https://github.com/user-attachments/assets/a18b0a8c-dac7-45f8-a874-55ebb68f5e6d" alt="drawing" width="800" />

* The installation wizard is shown in the screenshot below
* Follow the instructions for installing lombok for Eclipse by clicking the Install/Update button

<img src="https://github.com/user-attachments/assets/2a2c9c44-7121-4b59-b7cd-04446cdefbf0" alt="drawing" width="800" />


### Download And Install NPM and Node

* Node.js is a JavaScript runtime environment that allows you to execute JavaScript code outside of a web browser, typically for building server-side applications and command-line tools. 
* npm (Node Package Manager) is the default package manager for Node.js, used to find, install, manage, and share reusable JavaScript code packages and dependencies.
* In your browser enter the following URL https://nodejs.org/en/download
* Click the Windows Installer (.msi) button

<img src="https://github.com/user-attachments/assets/d773a92a-db03-4736-a9b6-4f087901cf0f" alt="drawing" width="800" />

* Open the Downloads folder and double click the downloaded node file
<img src="https://github.com/user-attachments/assets/62be6177-29d7-436b-a4cc-6a7d6395886a" alt="drawing" width="800" />

* Follow the instructions in the installation wizard
* Click the next button to install node

<img src="https://github.com/user-attachments/assets/7e5c901f-d27d-4b5e-8af7-0873cb054751" alt="drawing" width="800" />

* Confirm the installation in Command Prompt
* In Command Prompt type npm -v and press enter
* In command prompt type node -v and press enter

<img src="https://github.com/user-attachments/assets/2b462cbd-18d8-4176-898e-2784a53ad78a" alt="drawing" width="800" />

### Download Git For Windows

* GIT is used for version control, allowing developers to track changes in source code, collaborate efficiently, and manage different versions of a software project.
* Enter the following URL in your browser https://git-scm.com/download/win to begin

<img src="https://github.com/user-attachments/assets/fbc76389-be08-4515-a2f1-22fc6f1850d5" alt="drawing" width="800" />

* Once the download is complete, locate the .exe file (e.g., ) and double-click it to start the installation wizard

<img src="https://github.com/user-attachments/assets/9bf0722c-c589-4c7e-b321-1d680609995f" alt="drawing" width="800" />

* Click the next button in the installation wizard to finish the setup

<img src="https://github.com/user-attachments/assets/9990fc8c-0b02-47d2-9963-7d33f0a73ac9" alt="drawing" width="800" />

* Confirm the installation in Command Prompt
* In Command Prompt type git --version and press enter to verify the installation

<img src="https://github.com/user-attachments/assets/bf585822-2b62-4527-98fa-748fee5fc50d" alt="drawing" width="800" />

### Download And Install Postman

* Postman is a software application used for API (Application Programming Interface) development, testing, and documentation.
* Enter the following URL in your browser https://www.postman.com/downloads/
* On the download page, locate the "Windows (64-bit)" download option and click on it. 

<img src="https://github.com/user-attachments/assets/15e3c40b-3eef-465d-9f3a-4e26a3a7d5a8" alt="drawing" width="800" />

* In your Downloads folder double and follow the instructions in the installation wizard
* This will automatically install postman, Postman might launch and present a welcome screen, asking you to sign in or create an account.
* You can usually "Skip and go to the app" or choose a lightweight client option to proceed without signing in immediately.

<img src="https://github.com/user-attachments/assets/fe0bfa4e-a50b-45bd-abe3-a79f082125c6" alt="drawing" width="800" />

* Click on the "+" icon or "New" button (usually in the top left) and select "HTTP Request".
* In the URL bar type https://postman-echo.com/get?message=Hello&Audience=World!
* Ensure the HTTP method dropdown next to the URL is set to "GET".
* Click the "Send" button.
* If Postman is working correctly, you should see a response in the lower pane, status code of 200 OK and JSON data echoing the parameters you sent.

<img src="https://github.com/user-attachments/assets/9996963e-641b-4a37-bc50-db80c82296a3" alt="drawing" width="800" />

### Official Documentation

* [GitHub Account Setup](https://docs.github.com/en/get-started/onboarding/getting-started-with-your-github-account)
* [GitHub Quick Start Repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories)
* [OpenJDK Downloads](https://jdk.java.net/archive/)
* [OpenJDK Install](https://openjdk.org/install/)
* [Gradle Install](https://gradle.org/install/)
* [Gradle Guildes](https://gradle.org/guides/)
* [Spring Topical Guides](https://spring.io/guides#topical-guides)
* [Node Documentation](https://nodejs.org/docs/latest/api/)
* [PostmanAPI](https://community.postman.com/t/postman-api-testing-tutorial-for-beginner/64511)
* [MVN Repositories](https://mvnrepository.com/)