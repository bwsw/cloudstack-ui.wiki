# Release 1.0.6 Overview

CloudStack-UI 1.0.6 is released on July, 22, 2017. The release adds new functions and fixes several bugs. It also includes deep refactoring of VM creation and display component. This release notes document covers main improvements delivered with the release.

## Refactoring 

Developers have spent more than a week refactoring the old code which was written without proper design on early project phase. Right now this component has been reimplemented from scratch. It helped to introduce new VM filtering and grouping interface. Also, the refactoring was vital because the team is planning to implement additional display mode for all items. Currently the UI supports "cards" view which is great when user has just several VMs, but for a user with lots of VMs list view similar to native ACS interface might be preferable. So in the next releases list view will be introduced for VMs and other objects.

![](https://box.bw-sw.com/f/d98380d1ed/?raw=1)

## Renewed VM tabs

Reorganized VM details tabs. Previously tabs were "keyword" labeled, in this release they were changed to icons. It helps  implementing more tabs with a compact and visually self-descriptive labels.

![](https://box.bw-sw.com/f/3c7b97d367/?raw=1)

NIC and SG details and configuration are moved to a separate tab which will help implementing additional network operations for advanced CS zones.

## Improved Resource Usage Bar

Resource usage bar allows switching between "used" and "free" presentations to help users understanding capabilities in a better way.

![](https://box.bw-sw.com/f/25492f8eff/?raw=1)

## Virtual Machines and Templates Tags

In the release VM tags and Template tags tabs are introduced. Unlike the native ACS interface which doesn't use tags, CloudStack-UI uses tags very extensively to provide additional UX capabilities. In the version tags tabs are implemented but in future versions tags will interact with UI plugins to provide additional capabilities like clientless SSH access.

## Moving from MDL to Material2

Since Angular Material 2 is mature now, includes better and more beautiful components we decided switching from MDL to Material2 which will be [completed](https://github.com/bwsw/cloudstack-ui/issues?utf8=%E2%9C%93&q=is%3Aissue%20is%3Aopen%20MDL%20Material2) in several iterations.

# Release 1.0.7 Expectations

Release 1.0.7 is expected to be released on August, 7th, 2017. The release is expected to include a new functionality. It is listed as follows:
- Templates to VM tags copy support (client-side);
- Web-SSH plugin, which enables SSH connection facility to VMs without desktop client installed;
- Pulse plugin, which enables displaying of CPU/RAM/IO/NET metrics per VM.


# Community Message

Dear community member, we will be thankful if you 
- try the project and provide us with a feedback;
- share the information about the project and the release in social media;
- mark the GitHub [repository](https://github.com/bwsw/cloudstack-ui) with star to support the project;
- join LinkedIn [group](https://www.linkedin.com/groups/13540203).