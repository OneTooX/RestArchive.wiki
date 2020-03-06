The OneTooX REST Push archiving solution allows a customer to have the documents and metadata of a OneTooX job delivered to their own systems. This can be used as a secondary channel after delivery to another channel such as Digital Post, remote print or e-Boks, or as a primary channel with no other delivery taking place.

To use the OneTooX REST Push archiving solution a customer must implement a REST service that the OneTooX system can push the job data to. The job data comes in a fixed format that the REST service must support. The input format and the response format are described below and they are also available live in the Test Service (see below) through the Swagger UI exposed by the service.

# OneTooX REST Push Service API
## Data Formats

The OneTooX REST Push client can deliver data in two formats, JSON and XML. Which format is used, depends on a setting the OneTooX administration that is configured by the otx support team on behalf of the customer. It can easily be changed if requested. Your service must support the format that is configured in the otx administration. The format is declared in the HTTP header Content-Type with either the value application/json or application/xml.

## Models and API details
See [OpenAPI specification](https://github.com/OneTooX/RestArchive/wiki/Service%20API.html)