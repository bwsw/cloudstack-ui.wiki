Cloudstack UI uses tags to implement some of its features. Tags used by Cloudstack UI are prefixed with `csui`. Below is the list of all tags used by Cloudstack UI:

| Tag   | Values  | Description   | Scope |
|-------------------------------- |-------------------------------------------  |-------------------------------------------------------------------------------------------------------------------------------------------  |-------------------------------- |
| status  | "removed"   | Entities with status=removed can be automatically deleted by https://hub.docker.com/r/bwsw/cloudstack-ui-cleaner/  | Global |
| csui.user.accent-color  | mdl color name  | Accent color of user interface  | User |
| csui.user.ask-to-create-vm  | "true" or "false"   | Whether to ask if a user wants to create a new virtual machine if there aren't any    | User |
| csui.user.ask-to-create-volume  | "true" or "false"   | Whether to ask if a user wants to create a new volume if there aren't any   | User |
| csui.user.first-day-of-week   | "0" or "1"  | First day of week. "0" - Sunday, "1" - Monday   | User |
| csui.user.lang  | "en" or "ru"  | Interface language  | User |
| csui.user.last-vm-id   | number  | Id of the last virtual machine. Used to auto-fill the name of a new virtual machine    | User |
| csui.user.primary-color   | mdl color name  | Primary color of user interface   | User |
| csui.user.session-timeout   | number  | Period of inactivity in minutes after which logout will happen  | User |
| csui.user.time-format   | "hour12" or "hour24"  | Whether to use 12 or 24 hour format   | User |
| csui.snapshot.description   | text  | Snapshot description  | Snapshot |
| csui.volume.description   | text  | Volume description  | Volume |
| csui.volume.status  | "removed"   | Volumes with status=removed can be automatically deleted by https://hub.docker.com/r/bwsw/cloudstack-ui-cleaner/  | Volume |
| csui.template.download-url  | url   | Download URL of a template  | Template |
| csui.vm.color   | hexcolor;hexcolor  | Color of a virtual machine. First part is card color, second part is text color (e.g. "#000000;#FFFFFF")   | Virtual Machine |
| csui.vm.description   | text  | Virtual machine description   | Virtual Machine |
| csui.vm.password   | text  | Virtual machine password   | Virtual Machine |
| csui.vm.group   | text  | Virtual machine group. Replaces native instance groups  | Virtual Machine |
| csui.vm.auth-mode  | "SSH", "HTTP" or both | Virtual machine with auth-mode=SSH  is accessible via WebShell   | Virtual Machine |
| csui.vm.http.protocol   | "HTTP" or "HTTPS"  | Virtual machine HTTP connection protocol  | Virtual Machine |
| csui.vm.http.port   | number  | Virtual machine HTTP connection port  | Virtual Machine |
| csui.vm.http.path | text | Virtual machine HTTP connection path | Virtual Machine |
| csui.vm.http.login | text | Virtual machine HTTP connection login | Virtual Machine |
| csui.vm.http.password | text | Virtual machine HTTP connection password | Virtual Machine |