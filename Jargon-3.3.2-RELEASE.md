Jargon 3.3.2-RELEASE is now available.  This includes compatibility with:

* iRODS 3.3.1 available [Here](https://www.irods.org/index.php/Release_Notes_3.3.1)
* iRODS 4.0RC1 available [Here](http://eirods.org/release/irods-4-0-0-release-candidate-1/)

There are lots of fixes and updates in this release that is recommended for these and prior versions of iRODS.  Please see the [Release Notes](https://raw.githubusercontent.com/DICE-UNC/jargon/3.3.2-RELEASE/README.txt)

API Docs are now available [here](http://dice-unc.github.io/jargon/3.3.2-RELEASE/apidocs/)

Developer notes are being developed [here](https://github.com/DICE-UNC/jargon/wiki/Developer-Notes)

## Overview

This release of Jargon represents a lot of testing and updates to ensure compatibility with the new community and consortium releases of iRODS, and has lots of bug fixes and cleanups.  Also, significantly, we've moved to GitHub. This is a definite plus for developers who wish to contribute to these open source libraries.  This is encouraged!

You'll find it easy to explore code using the GitHub features by going to [the DICE GitHub for Jargon](https://github.com/DICE-UNC/jargon).  There are lots of other projects and libraries that are migrating.

We're also moving away from the RENCI Maven repo towards Maven repo hosting within GitHub.  Our Maven repo is now another Git project [here](https://github.com/DICE-UNC/DICE-Maven).

### Building

You can check out the code as a Git repo at this [url](https://github.com/DICE-UNC/jargon.git) by saying:

`git clone https://github.com/DICE-UNC/jargon.git`

This downloads Jargon, ready to build with Maven, by going into the top-level Jargon directory and saying

`mvn install -Dmaven.test.skip=true`

We have you skip tests because all of the Jargon library tests use a real sandbox iRODS.  If you want to run the tests, check out these instructions [here](https://github.com/DICE-UNC/jargon/wiki/Setting-up-unit-tests), and you can remove the -D switch.

### Configuring Maven

If you want to get Jargon from Maven, use the following repositories:


`<repository>`
			`<id>dice.repository snaps</id>`
			`<name>dice.repository.snapshots</name>`
			`<url>https://raw.github.com/DICE-UNC/DICE-Maven/master/snapshots</url>`
			`<releases>`
				`<enabled>true</enabled>`
			`</releases>`
			`<snapshots>`
				`<enabled>true</enabled>`
				`<updatePolicy>always</updatePolicy>`
				`<checksumPolicy>warn</checksumPolicy>`
			`</snapshots>`
		`</repository>`
		`<repository>`
			`<id>dice.repository</id>`
			`<name>dice.repository</name>`
			`<url>https://raw.github.com/DICE-UNC/DICE-Maven/master/releases</url>`
			`<releases>`
				`<enabled>true</enabled>`
			`</releases>`
			`<snapshots>`
				`<enabled>true</enabled>`
				`<updatePolicy>always</updatePolicy>`
				`<checksumPolicy>warn</checksumPolicy>`
			`</snapshots>`
		`</repository>`




Then you can add a dependency on jargon (or any other jargon lib)



`<dependency>`
	`<groupId>org.irods.jargon</groupId>`
	`<artifactId>jargon-core</artifactId>`
	`<version>3.3.2-RELEASE</version>`
`</dependency>`

