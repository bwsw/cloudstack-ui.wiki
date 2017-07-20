# Release 1.0.6 Main Features Overview

CloudStack-UI 1.0.6 is released july, 22, 2017. The release adds new functions and fixes several bugs. It also includes deep refactoring for VM creation and display component. This release notes document covers main improvements of the release.

## Refactoring 

Developers have spent more than a week doing the refactoring the old code which was written without proper design on early project phase. Right now that component has been reimplemented from scratch. It helped to introduce new VM filtering and groupping interface. The refactoring also was vital because the team is planning implementing additional display mode for all items. Currently the UI supports "cards" view which is great for an user who has several VMs but another user with lots of VMs would like to have list view similar to native ACS interface. So in next releases list view will be introduced for VMs and other objects.

![](https://box.bw-sw.com/f/d98380d1ed/?raw=1)

## New VM tabs

Reorganized VM details tabs. Previously tabs were "keyword" labeled, in this release they were changed to icons. It helps  implementing more tabs with a compact and visually self-descriptive labels.

![](https://box.bw-sw.com/f/3c7b97d367/?raw=1)

NIC and SG details and configuration are moved to a separate tab which will help implementing additional network operations for advanced CS zones.

## Improved Resource Usage Bar

Resource usage bar allows switching between "used" and "free" presentations to help users understanding capabilities in a better way.

![](https://box.bw-sw.com/f/25492f8eff/?raw=1)




