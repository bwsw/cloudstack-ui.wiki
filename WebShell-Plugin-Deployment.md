# WebShell Plugin Deployment

To enable WebShell CloudStack-UI Plugin it is required to:
1. Run [WebShell](https://github.com/bwsw/webshell) container in the backend
2. Enable and configure WebShell plugin in config.json

## Starting WebShell Backend
Please check [Usage](https://github.com/bwsw/webshell#usage) section in the [WebShell](https://github.com/bwsw/webshell) repository

## WebShell configuration
Please configure `webShell` in the `extensions` section of the `config.json`
```
  "extensions": {
    ...,
    "webShell": {
      "address": "http://192.168.1.1:8018"
    }
  }
```
`webShell.address` is the address of a WebShell backend. WebShell will not be available unless an address is specified.

