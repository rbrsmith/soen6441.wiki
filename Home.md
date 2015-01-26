# Welcome to the soen6441 wiki!

## Topic:
implementing a computer-based version of the board game Discworld: Ankh-Morpork

## Team:


## Starting the Project with MAVEN 2 Support:
1. Clone the project at your machine (I assume you all know how, if not, ask and either Ross or I will help you)
2. Make sure you have the m2e plugin installed, it's what Eclipse uses to integrate with Maven. If you don't have it search for it in the Eclipse Marketplace (Help -> Eclipse Marketplace, find it there and install it)
3. Import the project into Eclipse: File -> Import -> (General -> Existing Projects into Workspace) or (Maven -> Existing Maven Projects)
You should be able to run it right off the bat and see whatever I'm printing on your console. Also, I don't think it's necessary but if you don't have JDK 8, you can download it, install it and make Eclipse point to it by tinkering with your preferences (Window -> Preferences -> Java -> Compiler and Installed JREs).

## Adding Libraries through MAVEN 2:

### Adding JUnite:
1. see the following [Link](http://maven.apache.org/surefire/maven-surefire-plugin/examples/junit.html) to see how to add JUnite.
2. We can either add the XML from the link I sent you or do it graphically if you have m2e
with right click -> Maven -> add dependency
3. also a useful setting to avoid having unused imports etc. :
Preferences -> Java -> Editor -> Save actions -> Activate & check "Organize Imports" & "Additional Actions"

## Misc Issues and Notes:


