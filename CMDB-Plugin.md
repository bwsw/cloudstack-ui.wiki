# CMDB Plugin

## Purpose

Supports Configuration Management DataBase (CMDB). CMDB is a special entity which helps configure applications over VMs by defining attributes in KV form which can be one of four types:
1. Account Attributes (global attributes specific to whole account)
2. Application Attributes (attributes specific to certain application)
3. VM attributes (attributes specific to certain VM in the application)
4. VM metrics (attributes specific to certain VM, but produced by VM and have volatile nature and historical values)

All these attributes can be used in two ways:
1. User Side to VM which allows transferring data to VM from the outer world
2. VM to User Side which allows transferring data from VM to the outer world

CMDB is served by separate cmdb server which is RESTful server connected to two storages:
1. Attribute storage which permits fast search operations and fast access to the last value.
2. TSDB which permits fast put and get operations for metrics.

There are four objects defined for all set of attributes:
1. Account (UUID)
2. Application (name)
3. VM (UUID)
4. Template (UUID)

The attributes must be derived (not copied) as follows:
```Account <- Application <- VM```

The attributemust be copied as follows:
```Template -> VM```

The plugin should support next operations:

Account:
1. createAccount(account)
2. deleteAccount(account) - deletes all including account entities

Application:
1. createApplication(account, application)
2. deleteApplication(account, application)

Template:

```scala
def createAccountAttribute(account, name, value, isVmChangeable): Boolean
```
creates an attribute in Account scope, fileds are
- account - account uuid where to create the attribute, it's checked against cloudstack
- name - attribute name (string up to 255 chars)
- value - attribute value (arbitrary string)
- isVmChangeable - either or not VM should change it thru VM API

```scala
def createApplication(account, name, description): Boolean
```
Creates application for the account. Fields are:
- account 
- name - a name of an application to create (32)
- description - optional description (255)

```scala
def deleteApplication(account, name): Boolean
```
Creates application for the account. Fields are:
- account 
- name - a name of an application to create (32)
- description - optional description (255)


```scala
def createApplicationAttribute(account, application, name, value, isVmChangeable): Boolean
```
creates an attribute in Application scope, fileds are
- account - account uuid where to create the attribute, it's checked against cloudstack
- application - application uuid where to create the attribute, it's checked against account-application
- name - attribute name (string up to 255 chars)
- value - attribute value (arbitrary string)
- isVmChangeable - either or not VM should change it thru VM API


```
def createApplicationAttribute(name, value, isVmChangePermitted): Boolean
def createVMAttribute(name, value, isVmChangePermitted): Boolean

def createTemplateAttribute(name, value): Boolean (always true)
def setTemplateAttribute(name, value): Boolean (always true)
```