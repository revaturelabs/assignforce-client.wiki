![Revature Logo](https://camo.githubusercontent.com/be446f0bb5d951352c80219182a2e9fd96d4dd9b/68747470733a2f2f6d656469612e676c617373646f6f722e636f6d2f73716c2f313236363134312f72657661747572652d7371756172656c6f676f2d313531383532393133393631382e706e67)

# Overview
The location component is supported by a single service, see [Location Service](../Service-API#location-service). The purpose is to manage the resources for locations, buildings, and rooms.

## Component functionality
To manage the resources CRUD operations are supported for all locations, buildings, and rooms. The resources must be created in that order. A location must be created before any buildings for that location and a building must be created before any rooms for that building.

## Roles capabilities
The SVP of Technology has full read/write permissions on all resources on the location component. Trainer has only read access