![Revature Logo](https://camo.githubusercontent.com/be446f0bb5d951352c80219182a2e9fd96d4dd9b/68747470733a2f2f6d656469612e676c617373646f6f722e636f6d2f73716c2f313236363134312f72657661747572652d7371756172656c6f676f2d313531383532393133393631382e706e67)

# Overview

The Settings component of the client application relies only on the [Settings Service](https://github.com/revaturelabs/assignforce-settings-service). The settings component allows the user to set up some basic settings for the entire application which is used by separated components to perform specific functionality.

## Component functionality
The settings component has editable fields for tweaking specific settings
* Timeline Trainers Per Page
  * Default number of trainers to display on the timeline see [Batches](../Batches)
* Reports Outgoing Grads
  * Default number of estimated graduates from each batch see [Reports](../Reports)
* Reports Candidates Incoming
  * Default number of estimated incoming associates for each batch see [Reports](../Reports)
* Minimum Batch Size
  * Default minimum number of expected associates when creating a batch see [Batches](../Batches)
* Maximum Batch Size
  * Default maximum number of expected associates when creating a batch see [Batches](../Batches)
* Default Batch Length
  * Default length of time a batch should span when creating a batch see [Batches](../Batches)
* Minimum Day Between Trainer Batches
  * Default grace period for a trainer before taking another batch see [Batches](../Batches)
* Default Batch Name Pattern
  * Pattern used for autogenerating a batch name see [Batches](../Batches)
    * $m -- 2 digit month
    * $y -- 2 digit year
    * $d -- 2 digit date
    * $c -- curriculum name

## Roles capabilities
SVP of technology has read/write access to this component. Trainer has read-only access