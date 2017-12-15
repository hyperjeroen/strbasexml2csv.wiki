# Welcome to the strbasexml2csv wiki!

This page contains some information of the strbasexml2csv program.

## What is strbasexml2csv?
strbasexml2csv (catchy name eh?) is a small utility to convert the XML file that can be exported from STRbase (http://strbase.org) to region-specific CSV files that can be loaded into LRmixStudio (see http://lrmixstudio.org/)

## How do I run it?
You need Java 1.5+ to run the program. Follow the following steps:  
1. Download the latest version of the Java runtime (http://www.java.com/)  
2. Download the strbasexml2csv jar from the github repo.  
3. Download the STRbase frequencies xml (http://strbase.org/frequencies/download)  
4. Start the tool by doubleclicking the jar, or using the following command line  
    `java -jar strbasexml2csv.jar`  
This will display a file selector where you can select the STRbase xml file, or  
    `java -jar strbasexml2csv.jar <insert the xml filename here>`  
this will use the supplied filename and not bother you with a file selection dialog.  
The region-specific CSV files will be written alongside the XML file (so be sure you have adequate permissions to write to this location)

## What do I need to build it?
You need JDK 1.5+ and Maven.

## Who made this?
I did :-)

## Do I need to pay for this?
Nope, it is released under the MIT license (see https://opensource.org/licenses/MIT)