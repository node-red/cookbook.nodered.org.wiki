To help co-ordinate content for the cookbook, this wiki will be used to track topics we want to cover.

If you want to contribute a recipe to the cookbook:

 1. check the list here for topics we want to cover.
 2. have a read of the [style guide](https://cookbook.nodered.org/styleguide)
 3. clone the repository, add your recipe and send us a pull request

If you want to discuss any aspect, come join us in the #docs channel on [slack](https://nodered.org/slack).

Topics in _italics_ are high-level themes and may need breaking down into multiple recipes.
### Basics
  see [Basics](https://cookbook.nodered.org/basic)

#### Messages

 - [Set a message property to a fixed value](https://cookbook.nodered.org/basic/set-message-property-fixed)
 - [Delete a message property](https://cookbook.nodered.org/basic/delete-message-property)
 - [Move a message property](https://cookbook.nodered.org/basic/move-message-property)
 - [Map a property between different numeric ranges](https://cookbook.nodered.org/basic/map-between-different-number-ranges)

#### Flow control

 - [Trigger a flow whenever Node-RED starts](https://cookbook.nodered.org/basic/trigger-on-start)
 - [Trigger a flow at regular intervals](https://cookbook.nodered.org/basic/trigger-at-interval)
 - [Trigger a flow at a specific time](https://cookbook.nodered.org/basic/trigger-at-time)
 - Route a message based on one of its properties
 - Route a message based on a context property
 - Perform an operation on each element in an array
 - Trigger a flow if a message isn’t received after a defined time
 - Limit the rate of messages passing through a flow
 - Trigger a flow when a message property changes value
 - Create a simple state machine

#### Error handling

 - Trigger a flow when a node throws an error
 - Automatically retry an action after an error

#### Working with data formats

 - Convert to/from JSON
 - Convert to/from XML
 - Convert to/from YAML
 - Convert to/from CSV
 - Extracting data from an HTML page (Notes:[[Extracting data from an HTML page]])
 - Split text into one message per line

### HTTP endpoints
 - [Create an HTTP Endpoint](https://cookbook.nodered.org/http/create-an-http-endpoint.html)
 - [Handle query parameters passed to an HTTP endpoint](https://cookbook.nodered.org/http/handle-query-parameters.html)
 - [Handle url parameters in an HTTP endpoint](https://cookbook.nodered.org/http/handle-url-parameters.html)
 - [Access HTTP request headers](https://cookbook.nodered.org/http/access-http-request-headers.html)
 - [Include data captured in another flow](https://cookbook.nodered.org/http/include-data-from-another-flow.html)
 - [Serve JSON content](https://cookbook.nodered.org/http/serve-json-content.html)
 - [Serve a local file](https://cookbook.nodered.org/http/serve-a-local-file.html)
 - [Post raw data to a flow](https://cookbook.nodered.org/http/post-raw-data-to-a-flow.html)
 - [Post form data to a flow](https://cookbook.nodered.org/http/post-form-data-to-a-flow.html)
 - [Post JSON data to a flow](https://cookbook.nodered.org/http/post-json-data-to-a-flow.html)
 - [Work with cookies](https://cookbook.nodered.org/http/work-with-cookies.html)
 - Secure my HTTP flow endpoints
 - Create a web-based file upload capability ([ref](https://groups.google.com/forum/#!topic/node-red/wVreRiBOoJ4))
 - [[Create an admin configuration API endpoint]]
 
### HTTP requests

 - [Simple GET request](https://cookbook.nodered.org/http/simple-get-request.html)
 - [Set the url of a request](http://cookbook.nodered.org/http/set-request-url.html)
 - [Set the url of a request using a template](http://cookbook.nodered.org/http/set-request-url-template.html)
 - [Set query string parameters](http://cookbook.nodered.org/http/set-query-string.html)
 - [Get a parsed JSON response](http://cookbook.nodered.org/http/parse-json-response.html)
 - [Get a binary response](http://cookbook.nodered.org/http/get-binary-response.html)
 - [Set a request header](http://cookbook.nodered.org/http/set-request-header.html)

### MQTT

 - [[MQTT Basics]]
 - [Connect to an MQTT broker](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/connect-to-broker.md)
 - [Publish messages to a topic](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/publish-to-topic.md)
 - [Set the topic of a published message](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/set-publish-topic.md)
 - [Publish a retained message to a topic](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/publish-retained-message.md)
 - [Subscribe to a topic](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/subscribe-to-topic.md)
 - [Receive a parsed JSON message](https://github.com/SenseTecnic/cookbook.nodered.org/blob/mqtt-recipes-1/mqtt/receive-json.md)
 - Connect securely to an MQTT Broker

### WebSockets

 - Create a websocket listener endpoint 
 - Send and receive messages using websocket listener
 - Connect to an websocket endpoint as a client  
 - Send and receive messages to websocket client endpoint 

### TCP/UDP

### Logic/Flow Control

 - _branching a flow_
 - _looping_
 - _watchdog - trigger_
 - _report by exception_

### State machines

### Functions

_Suggest section for functions where we provide simple info on Javascript, how to use the APIs available for function nodes based on [Writing Functions](http://nodered.org/docs/writing-functions)._

 - Generate a new message using Javascript
 - Send data to multiple outputs
 - _see [Writing Functions](http://nodered.org/docs/writing-functions)_
 - Access different parts of a msg object (see [here](https://groups.google.com/d/msg/node-red/qA6e5nucziE/D12qkmikCwAJ) for examples)
 - Calculate a result using messages from two different inputs

### JSONata

 - [[JSONata Recipes]]

### Error handling

 - _catch an error_
 - _retry an action after an error_

### Storage

 - Write data to a local file
 - Read data from a local file
 - _for all X in dbs_
 - _insert data into db X_
 - _query data from db X_
 - _Collect data in memory temporarily_
 - _Collect data and periodically save in a database_
 - How to use the storage plugin to save flows to a database
 - [[How to backup flows and related configuration]]

### Raspberry Pi

### Configuration

 - Configure to use SSL using a self signed certificate (https://github.com/TotallyInformation/SelfSigned-Cert-Creator)
 - [[How can I make reinstallation of nodes easier]]? On a Node.JS upgrade for example

### Dashboard

 - colouring text based on value
 - responsive switches
 - *Angular recipes*
   - [[How to take actions when data changes]]
   - [[How to access Node-RED's msg object in the browser]]

### Logging
 - [_configure for external logging_](https://node-red.slack.com/archives/faq/p1484831451000036)

### Security
 - [[How to safely expose Node-RED to the Internet]]
 - [[How to stop people editing flows]]
 - [[How to restrict access to all web pages]]
 - [[How to encrypt all traffic between the browser and Node-RED application]]
 - [[Using Express middleware to add authentication & authorisation]]
