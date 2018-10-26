# View Logs Plugin

This extension is an [API plugin](https://github.com/bwsw/cloud-plugin-vm-logs#deployment) featured with the UI that our team has developed to process and view virtual machine logs which are handled by ELK and delivered by Filebeat. The extension is activated in the CloudStack-UI configuration file after installing it into CloudStack and deploying the required components. The version of the plugin matches Apache CloudStack version that it is built for. The plugin is developed and tested only with Apache CloudStack 4.11.1.

After deployment, the *View logs* section is available in the CloudStack-UI. There a user can select the log files to display by setting up main parameters - a virtual machine and a date for which a user wishes to see the logs. Optionally, you can specify a time period and keywords to filter the log files.

![](https://github.com/bwsw/cloudstack-ui/blob/master/screens/Logs_List.png)

To make the *View logs* section available, first, deploy the View Logs plugin and then activate it via the `config.json` file. See details below.

## Deployment Instructions

Full instructions on the View Logs plugin deployment is presented at the [project page](https://github.com/bwsw/cloud-plugin-vm-logs#deployment).

To enable the View Logs plugin you need to:

1. Install the plugin into CloudStack.
2. Deploy necessary components: ElasticSearch, Filebeat, Logstash, Curator.
3. Enable the extension via the `config.json` file (see below).

## View Logs Configuration

Please, enable `vmLogs` in the extensions section of `config.json`:

```
"extensions": {
  ...,
  "vmLogs": true
}
```