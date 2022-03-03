# Overview 

Magma's releases are split between two categories: major and minor releases. Major releases (Ex. 1.2.0, 1.3.0) include planned features and are accompanied by an in-depth test report. Minor releases (Ex. 1.3.1, 1.3.2) are primarily for bug fixes and minor content updates. Some “new” features/content may slip in if not ready at time major release was cut.

The release notes and name can be found on the [Github Releases page](https://github.com/magma/magma/releases) and include test reports, key features and improvements, known issues, bug fixes, logs, and source code. 

# Release Process

The Magma release process is community driven and based on the needs of contributors. Community members are encouraged to create a release channel for each upcoming release where the community can align on what features to be worked on for the upcoming version. Each release should be led by one organization, ideally the group that has the largest code contribution for the upcoming release. The organization will be responsible for planning the features for the release, the timelines, and communication structure to the broader Magma community. Prior to a release candidate being cut, the community must first ensure that master is healthy. From there no additional code will be added and the candidate release will go through three main phases:

* Development - code creation, pull requests, CI checks, etc.
* Validation - system integration testing, performance testing, stability testing, etc.
* Release - the release is tagged, build created, communication to community, etc. 

If the candidate passes all of the steps above then it will be an official release. If issues are identified as part of this process then they will be fixed on master in order to restore it to a healthy status. One that is complete, a new release candidate can be cut. 

Releases should be conducted on a quarterly or shorter basis in order to minimize the amount of testing effort required. Minor releases can be conducted over a period of weeks. 

# Planning Documents

1. [Release Planning Template](https://docs.google.com/spreadsheets/d/1VAIz6J2KV8jozdikNsDcIwueWqRZvtaTynAECN3y2qw/edit?usp=sharing)
* Used to aggregate features under development across the Magma community and to align on the subset of features that will be included in the subsequent release. Additionally, the timeline tab can be used to share with the broader community the important milestone dates around cutting the release candidate and the conclusion of testing.

2. [Release Tracker](https://docs.google.com/spreadsheets/d/12_61HmMc2Yy6YYroYQyS_ac6oNJpwG1sMMZwmSOAlNk/edit?usp=sharing)
* Used to track the status for the set of features selected for the release. This provides project management functionality and visibility to the Magma community to track deliverables and understand the status of the release. Additionally, issues can be tracked separately in the second tab. This document can be reviewed by the community during the weekly release meeting. 

3. [Release Reports](https://github.com/magma/magma/releases)
* Used to share with the Magma community the features and changes made for the release. This report includes test reports, install scripts/logs, critical bug fixes, and key features/improvement descriptions. 