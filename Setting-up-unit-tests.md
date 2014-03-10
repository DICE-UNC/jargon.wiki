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

Edit these files to point to the iRODS grid you just created, and to utilize the various temporary directories.  Note as well that there are several options for what tests should be run.



