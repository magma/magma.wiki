# Overview 

Magma's releases are split between two categories: major and minor releases. Major releases (Ex. 1.2.0, 1.3.0) include planned features and are accompanied by an in-depth test report. Minor releases (Ex. 1.3.1, 1.3.2) are primarily for bug fixes and minor content updates. Some “new” features/content may slip in if not ready at time major release was cut.

The release notes and name can be found on the [Github Releases page](https://github.com/magma/magma/releases) and include test reports, key features and improvements, known issues, bug fixes, logs, and source code. 

# Release Process

The Magma release process is community driven and based on the needs of contributors. Community members are encouraged to create a release channel for each upcoming release where the community can align on what features to be worked on for the upcoming version. Prior to a release candidate being cut, the community must first ensure that master is healthy. From there a candidate release will go through three main phases:

* Development - code creation, pull requests, CI checks, etc.
* Validation - system integration testing, performance testing, stability testing, etc.
* Release - the release is tagged, build created, communication to community, etc. 

If the candidate passes all of the steps above then it will be an official release. If issues are identified as part of this process then they will be fixed on master in order to restore it to a healthy status. One that is complete, a new release candidate can be cut. 
