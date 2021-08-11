## GitHub Branching Overview
The DMP Roadmap uses several branches to manage development work and ensure that the _**master**_ branch always represents a stable version of the system.

* _**master**_: the latest stable version (not necessarily a marked release ... see [releases](#releases) below)
* _**development**_: the latest bug fixes and enhancements. These changes have not yet been released. This branch may or may not be stable.
* _**any other branches**_: represent bug fix and feature development that is not guaranteed to be stable

## Releases
The DMP Roadmap team operates in a semi-agile manner and participates in a bi-weekly sprint cycle when possible. You can always see what we're working on in our current sprint by following our [current sprint project](https://github.com/DMPRoadmap/roadmap/projects/3). The team finalizes the work at the end of the sprint and merges it into the _**master**_ branch. 

These soft releases have been tested and are in a stable condition. They represent a subset of updates that will be included in the next upcoming release. Each release is represented by a git tag and the specific bug fixes and enhancements addressed by the release will be outlined in the release notes.

The team reserves the right to publish releases outside of the standard quarterly release window if necessary. 

## Tracking Features and Development
* [Milestones](https://github.com/DMPRoadmap/roadmap/milestones) are assigned to multiple issues to group work being done that is related.  
  * Correlates to a feature.  
  * Major releases can defined by issues which are grouped via a label (ex: MVP)
* [Issue tracker](https://github.com/DMPRoadmap/roadmap/issues) to define work at a more granular level, using labels and milestones to categorize issues.  Issues are also used to report bugs and feature requests from users.
* The [project board](https://github.com/DMPRoadmap/roadmap/projects) is used to organize and prioritize current development.
* A Pull request for a feature can be tied to issues automatically by adding `fixes DMPRoadmap/roadmap#[issue number]` to your commit messages
* After work is complete a tag/release is generated  
* [Release notes](https://github.com/DMPRoadmap/roadmap/releases) are created for each new release 

## Table of Contents
* [Contributing code](https://github.com/DMPRoadmap/roadmap/blob/development/CONTRIBUTING.md)
* [Docker/Vagrant instant development environment](https://github.com/DMPRoadmap/roadmap-devenv)
* [Installation](https://github.com/DMPRoadmap/roadmap/wiki/Installation)
* [Branding](https://github.com/DMPRoadmap/roadmap/wiki/Branding)
* [Administration](Administration)
* [Troubleshooting](https://github.com/DMPRoadmap/roadmap/wiki/Troubleshooting)
* Concepts
  * [Data Model](https://github.com/DMPRoadmap/roadmap/wiki/Data-model)
  * [DB Schema](DB-Schema)
  * [Templates and Customizations](Template-Versioning-and-Customisation)
  * [Polymorphic Associations](Polymorphic-Associations)
* [Contributing code](https://github.com/DMPRoadmap/roadmap/blob/development/.github/CONTRIBUTING.md)
  * [Coding Conventions](https://github.com/DMPRoadmap/roadmap/wiki/Coding_Conventions)
  * [Testing Conventions](https://github.com/DMPRoadmap/roadmap/wiki/Testing_Conventions)
* [Upgrading from DMPOnline_v4](https://github.com/DMPRoadmap/roadmap/wiki/Upgrading-From-DMPOnline_v4)
* [Migrating from DMPTool](https://github.com/DMPRoadmap/roadmap/wiki/Migrating-From-DMPTool)