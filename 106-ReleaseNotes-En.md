# Release 1.0.6 Overview

On July 25, 2017 we released Cloudstack-UI 1.0.6. 
During the past sprint, project team concentrated on extensive code refactoring, which led to several bug-fixes and also allowed us to include new functions in the release.

Most important introductions of this release are new VM filtering and grouping interface, improved representation of resource usage bar, tabs for VM and Template tags and the time format choice.

Another far-reaching point of the release is our decision to migrate from MDL to Material2 with which we expect to deliver even more of the nice features.

An extended summary of the released features and improvements is provided below.

## Refactoring 

Developers have spent more than a week on refactoring the old code of VM creation which was written without proper design on early project phase. It has been reimplemented from scratch. 

## New interface for VM filtering and grouping 

A new component was created, which allows presenting a new interface for VM filtering and grouping in this release. In addition, this component will help to create a new way of VMs displaying - it will be possible to switch between views and a new form will be added - a table format similar to the one offered by the standard ACS interface.

![](https://box.bw-sw.com/f/d98380d1ed/?raw=1)

## Renewed VM tabs

Reorganized VM details tabs. Previously tabs were "keyword" labeled, in this release they were changed to icons. It helps to implement more tabs with compact and visually self-descriptive labels.

![](https://box.bw-sw.com/f/3c7b97d367/?raw=1)

NIC and SG details and configuration are moved to a separate tab "Network" which will help to implement additional network operations for advanced CS zones. 

## Improved Resource Usage Bar

Resource usage bar allows switching between "used" and "free" presentations to help users understanding capabilities in a better way.

![](https://box.bw-sw.com/f/25492f8eff/?raw=1)

## Virtual Machines and Templates Tags

The release introduces VM tags and Template tags tabs. Unlike the native ACS interface which doesn't use tags, CloudStack-UI uses tags very extensively to provide additional UX capabilities. In future versions tags will interact with UI plugins to provide additional capabilities like clientless SSH access.

![](https://box.bw-sw.com/f/3020cc58b5/?raw=1)

## Time format choice

Users have the possibility to choose a time format (AM / PM <-> 24h), which is not represented in the native ACS interface. This functionality allows users to use the system in a convenient time mode in different locations.

## Moving from MDL to Material2

Since Angular Material 2 is mature now, includes better and more beautiful components we decided switching from MDL to Material2 which will be [completed](https://github.com/bwsw/cloudstack-ui/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20MDL%20Material2) in several iterations.

# Deployment Instructions

The release can be found at GitHub releases (https://github.com/bwsw/cloudstack-ui/releases/tag/1.0.6)

Prepared Docker image is available at Dockerhub (https://hub.docker.com/r/bwsw/cloudstack-ui/).

You can pull it with: 
```bash
# docker pull bwsw/cloudstack-ui:1.0.6
```
The project changelog is here: https://github.com/bwsw/cloudstack-ui/wiki/Changelog

Deployment guide and project info can be found at GitHub pages: https://bwsw.github.io/cloudstack-ui/

# Release 1.0.7 Expectations

Version 1.0.7 is planned to be released on August, 7th, 2017. The release is expected to include new functionality as follows:
- Templates to VM tags copy support (client-side);
- Web-SSH plugin, which enables SSH connection facility to VMs without desktop client installed;
- Pulse plugin, which enables displaying of CPU/RAM/IO/NET metrics per VM.

# Community Message

Dear community member, we will be thankful if you 
- try the project and provide us with a feedback;
- share the information about the project and the release in social media;
- mark the GitHub [repository](https://github.com/bwsw/cloudstack-ui) with star to support the project;
- join LinkedIn [group](https://www.linkedin.com/groups/13540203).