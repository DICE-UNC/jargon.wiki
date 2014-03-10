Jargon libraries have a large set of unit tests that are useful for testing bugs and patches, and learning how to use different parts of the API.  These unit tests are meant to run against a prepared development instance of iRODS, which should be a local instance on the machine where tests are being run.

Note that these unit tests are actually a mix of unit and functional tests, and in order to be meaningful, they have to exercise lots of operations with files of various sizes.  For example, to fully test parallel transfers, files of large size are generated and transferred.  Be prepared for having the full suite run for up to 20 minutes, and for lots of data to be generated.  Sorry!  But that's the breaks, we could make the tests run in 20 seconds, but then they wouldn't test anything.

Here are the steps for running the tests:

**Install iRODS locally**

Use the iRODS RPM or build from source

**Configure 2 vaults**

-bash-4.1$ mkdir Vault1
-bash-4.1$ mkdir Vault2

We use this for creating two resources in the test scenarios

**Run the commands in the Jargon distro under jargon-core/test-scripts**

If installing iRODS 4.0 (eIRODS) use the testsetup-eirods.sh as a template.  If installing community pre iRODS 4.0, use testsetup.sh.  The main difference is how resources are created.

Edit these files to point to the iRODS grid you just created, and to utilize the various temporary directories.  Note as well that there are several options for what tests should be run.  I tend to run them one at a time by copy and paste so I can observe the iRODS responses and verify the information in each command.

It typically looks something like this:

`bash-4.1$ iadmin mkuser test1 rodsadmin`
`-bash-4.1$ iadmin moduser test1 password test`
`-bash-4.1$ iadmin aua test1 test1DN`
`-bash-4.1$ iadmin mkuser test2 rodsuser`
`-bash-4.1$ iadmin moduser test2 password test`
`-bash-4.1$ iadmin mkuser test3 rodsuser`
`-bash-4.1$ iadmin moduser test3 password test`
`-bash-4.1$ iadmin mkresc test1-resc "unix file system"  localhost:/var/lib/irods/Vault1`
`Level 0: Warning, resource host address 'localhost' will not work properly as it maps to the local host from each client.`
`-bash-4.1$ iadmin mkresc test1-resc2 "unix file system"  localhost:/var/lib/irods/Vault2`
`Level 0: Warning, resource host address 'localhost' will not work properly as it maps to the local host from each client.`
`-bash-4.1$ iadmin mkuser anonymous rodsuser`
`-bash-4.1$ iadmin mkgroup jargonTestUg`
`-bash-4.1$ iadmin atg jargonTestUg test1`
`-bash-4.1$ iadmin atg jargonTestUg test3`


**Configure the Maven settings.xml file for these settings by setting up a profile**

Jargon is built using Maven, if you are not familiar with it, than this might not immediately make sense!  Maven uses a 'POM' file to define how a project is built. In the Jargon pom.xml files is a step to create a .properties file that the unit tests take in.  The .properties file is based on the settings you place in a local settings.xml file in the .m2 directory of your use home.

In jargon-core, under the test-scripts directory, is a sample-maven-settings.xml file you can use to create your own settings.xml in your .m2 directory.

Look at that file, and plug in the settings you used in the previous iRODS setup step.

**Run mvn install -Dmaven.test.skip**

Run the Maven install by typing > mvn install -Dmaven.test.skip=true

This will run a Maven install and compile Jargon, in the process creating a testing.properties file in each subproject with the settings used by the unit test code.  Now you should be able to run tests, either in eclipse, or from Maven, by omitting the maven.test.skip flag.

They should work,and the issues you will get will be configuration in your settings.xml file, or by forgetting to run the elements of the test setup scripts.





