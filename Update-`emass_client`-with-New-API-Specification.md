# Update `emass_client` to new or updated eMASS API specification
This wiki page documents the process of updating the `emass_client` when the eMASS API specification changes.

## Useful Links
- [GitHub Action Generator](https://github.com/marketplace/actions/generate-client-library-w-the-openapitools-generator)
- [OpenApi Standards](https://www.openapis.org/)
- [OpenApi Generator](https://openapi-generator.tech/docs/generators/) 
  -	Generate clients, servers, and documentation from OpenAPI 2.0/3.x documents
  -	Provides detailed information for available codebase generators (configuration options, etc)
- [OpenApi Generators CLI](https://repo1.maven.org/maven2/org/openapitools/openapi-generator-cli/) 
- [OpenApi Differences (versions)](https://blog.stoplight.io/difference-between-open-v2-v3-v31#:~:text=There%20are%20currently%20two%20major,as%20an%20initial%20release%20candidate.)
-	[Generate a Python Packages](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

## Client Generation Resources
- [Ruby](https://openapi-generator.tech/docs/generators/ruby) 
- [Typescript-node](https://openapi-generator.tech/docs/generators/typescript-node) 
- [Python](https://openapi-generator.tech/docs/generators/python)
- [GitHub Link](https://github.com/OpenAPITools/openapi-generator)

---
## Generate Clients

Ruby (example shows using openapi_generator version 7.9.0)
```java
java -jar openapi_generators\openapi-generator-cli-7.9.0.jar generate -i eMASS_API_yaml\eMASSRestOpenApi-v3.22.yaml -g ruby -t templates\ruby -c templates\gem_config.json -o output\ruby\7.9.0
```

Typescript-axios (example shows using openapi_generator version 7.0.1)
```java
java -jar openapi_generators\openapi-generator-cli-7.0.1.jar generate -i yaml\eMASSRestOpenApi-v3.11.yaml -g typescript-axios -t templates\typescript-axios -c templates\typescript_config.json -o output\typescript-axios\7.0.1
```
Python (example shows using openapi_generator version 6.6.0)
```java
java -jar openapi_generators\openapi-generator-cli-6.6.0.jar generate -i yaml\eMASSRestOpenApi-v3.9.yaml -g python -t templates\python -c templates\python_config.json -o output\python\6.6.0
```
---
## Very OpenAPI CLI version used by the process
Use Docker to generate the clients, run the commands in the directory where the /local path is set – from this directory (D:\2-SourceCode\OpenApi_Tools>)

### Ruby
```shell
docker run --rm -v %cd%/local:/local openapitools/openapi-generator-cli generate -i local/eMASSRestOpenApi-v3.22.yaml -g ruby -t local/templates/ruby -c local/templates/gem_config.json -o /local/out/ruby/3.22
```

### Typescript-axios
```shell
docker run --rm -v %cd%/local:/local openapitools/openapi-generator-cli generate -i local/eMASSRestOpenApi-v3.22.yaml -g typescript-axios -t local/templates/typescript-axios -c local/templates/typescript_config.json -o /local/out/typescript-axios/3.22
```
### Python
```shell
docker run --rm -v %cd%/local:/local openapitools/openapi-generator-cli generate -i local/eMASSRestOpenApi-v3.22.yaml -g python -t local/templates/python/mustache -c local/templates/python_config.json -o /local/out/python/3.22
```

## Local Directory Structure

<img align="center" width="450" height="625" src="https://github.com/user-attachments/assets/5fa59e61-bf00-4262-9a94-bb375e346a3f">
