# I. YAML & JSON: Syntaxes for Defining Cloud Infrastructure
----
#### IaC
- A method to declare the resources that are needed in the cloud in using text files.

#### JSON and YAML
- Syntaxes are used by AWS to declare resources in the cloud
- Enables the definition of simple to complex infrastructure in a text
- Understanding the syntaxes of JSON and YAML are required to build IaC

# II. Introduction to JSON
---
#### JSON
- Syntax for storing and transporting data.
- It is a text-based format, so it is human-readable. 
- JSON documents are easily written. They store key-value pairs and arrays of data. A key-value pair is a set of two linked data items.
- Structured so that you can store complex data structures in a single JSON document. 
- Supports the simple exchange of complex data between computer systems.

#### Advantages of JSON
- Lightweight (minimal syntax and mockup) - good for APIs
- Easy for humans to read and write
- Easy for machines to parse and generate

#### Disadvantages of JSON
- No native support for binary data
- Does not have built-in support for storing multimedia formats such as images in JSON

#### JSON Building Blocks: Objects
- Braces act as a container
- JSON uses universal data structures:
	- An object is an unordered set of key-value pairs
	- An object begins and ends with braces
	- Each key is followed by a colon
	- Each key-value pair is separated by a comma

#### JSON Building Blocks: Arrays
- Used when key can have multiple values
- Brackets hold the values

```
{
	"type": "cake",
	"flavor": "chocolate",
	"toppings": [
		"mango",
		"strawberry"
	
	]
}
```

# III. Introduction to YAML
---
#### YAML
- Human-readable data serialization language for configuration files and data description
- Designed to be portable with programming languages
- Provides similar capabilities to JSON

#### Advantages of YAML
- Optimized for readability
- Less verbose than JSON 
- Supports embedded components
- Many people find it easier to debug

#### YAML Syntax Basics
- Use white spaces for indentation to denote and create data structures
- Add a commend by using hash
- List uses brackets and comma
- Associate arrays use key-value pair
- Strings are normally not in quotes
