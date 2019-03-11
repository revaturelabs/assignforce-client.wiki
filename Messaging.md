![](https://github.com/revaturelabs/assignforce-client/blob/staging/src/assets/revature_logo_250.png)
# Messaging
Assignforce utilizes AWS SQS and AWS SNS for messaging between services in the MSA. Use of the messaging service is necessary to communicate changes in the state of domain models to services which whole dependencies on those models so that they can  update accordingly. The current working model is to stringify object state to JSON and send this string as a message to a topic exchange with a descriptive routing-key. All consuming services hold a queue with bindings defined to pick up relevant messages.

## Producer Service Routing-Keys

### _Producers should send messages to the appropriate SNS topics. Consumers should subscribe to the appropriate SQS queue_

## Skills
* Producers 
  * AFSkillAdd
  * AFSkillDel
* Consumers 
  * AF_CURRICULUM_SKILL_ADD_Q
  * AF_CURRICULUM_SKILL_DEL_Q
  * AF_TRAINER_SKILL_ADD_Q
  * AF_TRAINER_SKILL_DEL_Q

