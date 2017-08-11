# How to Deploy and Configure Pulse Plugin

> Pulse Plugin works only for KVM hypervisor right now.

Please make sure that you have [cs-pulse-server](https://github.com/bwsw/cs-pulse-server) and [cs-pulse-sensor](https://github.com/bwsw/cs-pulse-sensor) to be able to work with Pulse Plugin.

To enable Pulse Plugin you need:
1. Configure Plugin in `config.json`
2. Run docker container with correctly specified `cs-pulse-server` endpoint

## Pulse configuration
Please enable `pulse` in the `extensions` section of the `config.json`
```
  "extensions": {
    ...,
    "pulse": true
  }
```

## Running `cloudstack-ui` docker container
```
docker run -d -p 80:80 --name cloudstack-ui \
           ...
           -e PULSE_PLUGIN_ENDPOINT=http://url/to/cs-pulse-server \
           ...
           -v /path/to/config.json:/static/config/config.json \
           bwsw/cloudstack-ui
```


