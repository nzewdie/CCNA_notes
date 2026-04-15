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
- 
