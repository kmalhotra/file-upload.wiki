The objective is to define a high level architecture for a highly scalable file upload system.

The language of choice is Java but similar implementations can also be supported in other Languages/Frameworks as well.

# Environment

* Java: 1.8
* MySql: 8.0
* Spring Boot: 2.3.1
* Docker(Mac): 19.03
* Liquibase: 3.0

# High level Features of the Application

## Authentication

We will be using Spring Security OAuth2 with JWT for managing authentication.
## Access Control

We will be using Spring Security Acl for authorisation of requests.

## File Upload Service

We would be using Cloud storage to store files. A document resource will be created in the resource server which contain the meta data on the file and a reference the actual resource on the cloud. 

We will be using **Vallet Key Pattern** for file storage and access on cloud storage. All major cloud providers support Valet Key Pattern:
* AWS via Pre-signed Url's.
* Azure via Shared Access Signature.
* GCP via signed Url

In this pattern, User requests to POST a document with the Resource Server, resource Server validates the request for eligible file size and file type, once validated, it will fetch the Signed Url(or SAS/Pre-signed Url) from the cloud provider which provides a time bound, limited POST access on the cloud bucket. Client POST's the document on the cloud bucket.

When user wants to access the file/document, it makes a GET call to the Resource server to fetch the meta-data(document) on the file and also a time bound, limited GET access signed Url(or SAS/Pre-signed Url).

This approach help save bandwidth, compute and memory resource on the resource server while working with large files in the system.

## Cloud Storage model

We will be using 3 different cloud storage buckets with different privileges and access patterns. Each bucket will be based on **Least Privilege Security Principle**
* ### Temporary Bucket: 
Each file will be first uploaded in this bucket. Once a file is uploaded in this bucket, an event will be raised via cloud storage and a lambda function will be triggered, which will be responsible for sanitising and compressing the file and moving it to the permanent bucket.
This will be a private bucket.
* ### Permanent Bucket:
This is where the sanitised and Compressed files are kept, this is also a private bucket which can be accessed only using Signed Url's.
* ### Public Bucket:
This is where a publicly shared files are kept. When a user wants to share one of his uploaded file publicly, user will make a request to the resource server which will trigger a lambda/worker thread, which will move the file from permanent bucket to the public bucket, fetch a tiny URL from a URL Shortener service and update the resource server with the shortened URL.

## Database Migrations

We will be using liquibase to manage database migrations.


# Use Cases

## File Upload
![FileUpload](https://user-images.githubusercontent.com/8871029/86509041-952a2280-be02-11ea-8ffc-62aeaf3c0228.png)

## Share file Publicly
![FileSharing](https://user-images.githubusercontent.com/8871029/86509254-2352d880-be04-11ea-89e1-0501adb9e39d.png)
