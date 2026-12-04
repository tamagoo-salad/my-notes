#### API
- Provides programmatic access to an application
	- The client application sends a request to the server application by using the server application's API.
	- The server application returns a response to the client applications
- Benefits of API:
	- Provides access to an application's functions without using a GUI
	- Provides a consistent way to invoke an application's functions

#### RESTFUL APIs
- Representations State Transfer (REST)
- An interface that two computer systems use to exchange information securely over the internet
- Is designed for loosely coupled network-based applications
- Communicates over HTTP
- Exposes resources at specific URIs
- It replaces SOAP (Simple Object Access Protocol)

#### RESTful API Design Principles
- Uniform interface
- Stateless
- Cacheable
- Layered System
- Code on demand (optional)

#### RESTful Components
| Components   | Description                                                                                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client**   | - Users who want to access information from the web<br>- It can be a person or a software system that uses the API                                                              |
| **Resource** | - Information that different applications provide to their clients.<br>- It can be any type of data<br>- The machine that gives the resource to the client is called the server |
| **Request**  | - Sent by the client to the server                                                                                                                                              |
| **Response** | - What the server sends back to the client for its request.                                                                                                                     |

#### REST request format
- Endpoint as a URL
- Method:
	- GET: To read a source
	- POST: To create a resource
	- PUT: To update an existing resource
	- DELETE: To delete a resource
- Header
- Body (Data)


| Concept                 | Explanation                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Endpoint**            | - Form of URL<br>- The URL provides a way for the client to notify the server about the resources that it wants to interact with. |
| **Method**              | - Different processes that are used to interact with the API                                                                      |
| **Header**              | - Contains the request's metadata                                                                                                 |
| **Body of the Request** | - Is the data that the client sends to the server                                                                                 |

#### HTTP Status Codes

| Status Code Group | Description            |
| ----------------- | ---------------------- |
| **1xx**           | Informational response |
| **2xx**           | Success                |
| **3xx**           | Redirection            |
| **4xx**           | Client errors          |
| **5xx**           | Server errors          |

#### REST example with cURL

| Options | Description                                                                                                                                      |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| -i      | Indicates that the response should include the response headers                                                                                  |
| -X      | Indicates the method that you are invoking                                                                                                       |
| -d      | Commonly used with POST or PUT methods and provides the data (body) that is being sent to the REST server.                                       |
| -H      | Passes header information. The header information can contain information, such as the content type, which an acceptable response will include.  |

#### Amazon API Gateway
- Creates and maintains APIs
- Fully managed service that handles scaling, access control, and monitoring
- Work with AWS Lambda so that you can create serverless APIs

#### API Gateway Benefits
| Benefits                       | Description                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Efficient API Development**  | Run multiple versions of the same API simultaneously with API Gateway, which gives you the ability to quickly iterate, test, and release new versions.                    |
| **Performance at any scale**   | Provide end users with the lowest possible latency for API requests and responses by taking advantage of the AWS global network of edge locations using Amazon CloudFront |
| **Cost savings at scale**      | Decrease your costs as your API usage increases per Region across your AWS account using the tiered pricing models for API requests.                                      |
| **Monitoring**                 | Monitor performance metrics and information on API calls, data latency, and error rates from the API Gateway dashboard                                                    |
| **Flexible security controls** | Authorize access to your APIs with AWS IAM and Amazon Cognito                                                                                                             |
| **RESTful API options**        | HTTP APIs are the best way to build APIs for a majority of use cases because they can be significantly cheaper than REST APIs                                             |
