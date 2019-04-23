# Local Testing
Assignforce is developed with support from an MSA. Developing locally can't rely on running all the services locally. The client is setup to run standalone with support from a JSON-SERVER api. To run the application locally, simply run `npm run json-server`. This will start up the JSON-SERVER rest api. Then run `npm run dev:server`. This will start the angular application with the proper environment setup to make http calls to the JSON-SERVER api.

# Project References
* [Assignforce Client](https://github.com/revaturelabs/assignforce-client) 
* [Batch Service](https://github.com/revaturelabs/assignforce-batch-service) 
* [Curriculum Service](https://github.com/revaturelabs/assignforce-curriculum-service) 
* [Trainer Service](https://github.com/revaturelabs/assignforce-trainer-service) 
* [Skill Service](https://github.com/revaturelabs/assignforce-skill-service) 
* [Filehandler Service](https://github.com/revaturelabs/assignforce-filehandler-service) 
* [Location Service](https://github.com/revaturelabs/assignforce-location-service) 
* [Settings Service](https://github.com/revaturelabs/assignforce-settings-service) 
* [Gateway](https://github.com/revaturelabs/assignforce-gateway-service) 
* [Config Server](https://github.com/revaturelabs/assignforce-config-server) 