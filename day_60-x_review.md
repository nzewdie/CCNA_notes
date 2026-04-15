# Day 60 JSON, XML, & YAML
- Data Serializatoin:
  - Data seralizatoin is the process of converting data into a standardized format/structure that can be stored (in a file) or transmitted (over a network) and reconstructed later (by a diffrent app)
    - This allows the data to be communicated between applicatoins in a way both applications understand.
  - Data serializatoin languages allow us to represnet variables with text.

- JSON (JavaScript Object Notation):
  - Is an open standard file format and data interchange format that uses human-readable text to store and transmit data objects.
  - It is standardized in RFC 8259
  - It was derived from JavaScript, but it is language-independent and many modern programming languages are able to generate and read JSON data.
    - REST APIs often use JSON
  - Whitespace is insignificant
  - JSON can represent four 'primitive' data types:
    - string  
    - number
    - boolean
    - null
  - JSON also has two 'structured' data types:
    - object (aka dictionary): is an unorderd list of key-value pairs (varibles).
      - Objects are surrounded by curley brackets {}.
      - The Key is a string
      - The Value is any valid JSON data type ( primitive or strucutred)
      - The Key and value are seperated  by a colon : .
      - If there are muliple key-value pairs, each pair is seperated by a comma
    - array : is a series of values seperated by commas
      - not key-value pairs
      - the values don't have to be the same data type 
- XML (Extensible Markup Languague) was developed as a makrup languge, but is now used as a general data serialization language. ex. HTML
  - format : <key>value</key>
- YAML (YAML Aint Markup Langugue)
  - Used by the network automation tool Ansible
  - YAML is very human-readable
  - Whitspace is significant
  - key values = key:value  


# Day 61 REST APIs
- API Review:
  - An API ( Applicatoin programming interface) is a software interface that allows two applications to communicate with each other.
  - APIs are essentail not just for network automatoin, but for all kinds of applicatoins
  - IN SDN architecture, APIs are used to communicate between apps and the SDN controller (via the NBI), and between the SDN controller and the netowrk devices (via the SBI)
  - The NBI typically uses REST APIs.
- CRUD :
  - CRUD (Create, Read, Update, Delete) refers to the operateions we perform using REST APIs
    - Create : operations are used to create new variables and set thier initial values.
      - ex. create varible "ip_address" and set the value to "10.1.1.1"
    - Read : Operations are used to retrive the value of a variable
      - ex. what is the value of varibel "ip_address"?
    - Update: Operations are used to change the value of a variable
      - ex. Change the value of variable "ip_address" to "10.2.3.4"
    - Delete: oepratoins are used to delete varibles
      - ex. delete variable "ip_address"
  - HTTP uses verbs (aka. methods) that map to these CRUD operations
    - POST = Create
    - GET = Read
    - PUT, PATCH = Update
    - DELETE = Delete 
  - REST APIs typically use HTTP
 
- HTTP Request:
  - When an HTTP client sends a request to an HTTP server, the HTTP header includes informatoin like this:
    - An HTTP verb ( ex. GET)
    - A URI (Uniformed resouce identifier), indications the resouce it is trying to access
      - basiclly a url ( ex https://autority.com/path/of/URI)
  - The HTTP request can include additional headers which pass additional information to the server
    - ex. Accept header, which informs the server about the type(s) of data that can be sent back to the client
      - ie. Accept: application/json or Accept: applicaoitn/xml
  - When a REST client makes and API call (request) to a REST server, it will send and HTTP request like the one above.
    - REST APIs dont have to use HTTP for communicaotin, although HTTP is the most common choice
- HTTP Response:
  - The server's response will include a status code indicating if the request succeeded or failed, as well as other details.
  - the first digit indicates teh class of the response:
    - 1xx informational: the request was received, continuing process
      - ex. 102 proccessing : server is curently processing the request  
    - 2xx successful: the request was sucessfully received, understood, and accepted
      - 200 ok : indicates the request succeded ( can be done in response to a GET message)
      - 201 created: indicates a new resource was created ( can be in response to POST messege) 
    - 3xx redirectoin: further action needs to be taken in order to complete the request (ex. URI was moved somewhere else)
      - 301 moved permanently 
    - 4xx client error: the request contains bad syntax of cannot be fulfilled
      - 403 unauthorized : means the client must authenticate to get a response
      - 404 not found : means the requested resouce was not found 
    - 5xx server error: the server failed to fulfill an apparently valid request
      - 500 internal server error: means the server encountered something unexpected that it doesn't know how to handle
     


- REST:
  -  
