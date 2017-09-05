# API Gateway

## Introduction
API Gateway is the set of background services that enables various components of Welloculus to fetch and display the data received from different data sources. API Gateway connects to provider or facilitator data stores, based upon the type of data requested and with given user id.
It additionally provides services for wellie and connects to API.AI for NLP (Natural language processing).
 
## Connected Components
API Gateway is a major component of Welloculus Architecture and it needs to connect to multiple components of Welloculus. Currently following component are supported by API Gateway –

### Welloculus Mobile App
For all the configurational data, Welloculus mobile application calls the APIGateway services. It supports both read and write queries. All these services works as in user specific manner.

### Wellie
Wellie uses APIGateway as interface for API.AI cloud services. Wellie sends all the queries to APIGateway, which in turn sends a request to API.AI. It processes the response based upon received action and sends back the compiled response to wellie in natural language. 

### Cockpit
APIGateway works as backend system to cockpit and provides APIs to be consumed by it. These APIs includes devices, users or the health records based upon various filters.

### Mongo DB 
API Gateway connects to MongoDB for user and provider related data and provides response to the various components. Device data also resides on MongoDB which can be fetched to show reports on Cockpit or mobile app. Some wellie specific data is also stored here to handle dynamic queries.

### API.AI 
API.AI is used in API Gateway to enable NLP (Natural language processing) in Wellie. API Gateway uses API.AI SDK to manage connection and send the query request to server. Received response is then processed based upon the action returned from API.AI server.

## Web Services
All the web services in API Gateway have their API path in below syntax –
    `http://<host>:<port>/ApiGateway/<role>/<dataModel>/<operation>`
Currently supported roles are –
* Provider
* Facilitator
* Wellie
Currently supported Data Models are –
### Devices
Supported Operations –
* Get Devices
* Get Device by Id
* Add Device
* Delete Device
* Update Device
### Patients 
Supported Operations –
* Get Patients
* Get Patient by Id
* Add Patient
* Delete Patient
* Update Patient

### Health Records 
Supported Operations –
* Get Health Records

## Installation Guidelines
### Prerequisites
1. Install and Setup JDK.  
2. Install and setup MongoDB. Use this Guide for setup and populate MongoDB.  
3. Create an agent on API.AI. Please refer to the guide here.   

### Build and Run
1. Take a pull/fork from this location on Github.  
2. Go to properties file at location -  
    `<GIT Directory>/APIGateway/src/main/resources/application.yml`  
3. Update the properties here, mainly –  
* API.AI Token  
* MongoDB credentials  
* Server Port  
  
4. This is a spring boot project so call following command to build the code –  
    `mvn clean package -Dmaven.test.skip=true -Dspring.profiles.active=de`  
5. This would create a jar file in the target directory. Run following command to execute this Jar.  
    `java – jar <Jar Name>  --spring.profiles.active=dev`  
6. Test the jar by calling any URL in form –  
    `http://<host>:<port>/ApiGateway/provider/devices/getDevices`  
