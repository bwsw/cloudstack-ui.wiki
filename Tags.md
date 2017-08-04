Cloudstack UI uses tags to implement some of its features. Tags used by Cloudstack UI are prefixed with `csui`, while tags used by Cloudstack UI extensions are prefixed with `csext`. Below is the list of all tags used by Cloudstack UI and Cloudstack UI extensions:

| Tag   | Values  | Description   |
|-------------------------------- |-------------------------------------------  |-------------------------------------------------------------------------------------------------------------------------------------------  |
| csui.security-group.status  | "removed"   | Security groups with status=removed can be automatically deleted by https://hub.docker.com/r/bwsw/cloudstack-ui-cleaner/  |
| csui.snapshot.description   | text  | Snapshot description  |
| csui.template.download-url  | url   | Download URL of a template  |
| csui.user.accent-color  | mdl color name  | Accent color of user interface  |
| csui.user.ask-to-create-vm  | "true" or "false"   | Whether to ask if a user wants to create a new virtual machine if there aren't any    |
| csui.user.ask-to-create-volume  | "true" or "false"   | Whether to ask if a user wants to create a new volume if there aren't any   |
| csui.user.first-day-of-week   | "0" or "1"  | First day of week. "0" - Sunday, "1" - Monday   |
| csui.user.lang  | "en" or "ru"  | Interface language  |
| csui.user.number-of-vms   | number  | Number of virtual machines. Does not strictly correspond to the actual number and is used to auto-fill the name of a new virtual machine    |
| csui.user.primary-color   | mdl color name  | Primary color of user interface   |
| csui.user.session-timeout   | number  | Period of inactivity in minutes after which logout will happen  |
| csui.user.time-format   | "hour12" or "hour24"  | Whether to use 12 or 24 hour format   |
| csui.vm.color   | hexcolor;hexcolor (e.g."#000000;#FFFFFF")   | Color of a virtual machine. First part is card color, second part is text color   |
| csui.vm.description   | text  | Virtual machine description   |
| csui.vm.group   | text  | Virtual machine group. Replaces native instance groups  |
| csui.volume.description   | text  | Volume description  |
| csui.volume.status  | "removed"   | Volumes with status=removed can be automatically deleted by https://hub.docker.com/r/bwsw/cloudstack-ui-cleaner/  |
| csext.webshell.auth-mode  | "SSH"   | Virtual machine with auth-mode=SSH is accessible via WebShell   |
| csext.webshell.port   | number  | SSH connection port   |
| csext.webshell.user   | text  | SSH user name   |
