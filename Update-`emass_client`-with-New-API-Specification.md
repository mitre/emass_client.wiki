# Update `emass_client` with new or updated eMASS API specification
This wiki page documents the process of updating the `emass_client` when the eMASS API specification changes.

## Prepare the Development Environment
1. Clone the [emass_client repo](https://github.com/mitre/emass_client) to the local computer
2. Create a [Local Directory Structure](#local-directory-structure) (not inside the cloned repo)
3. Copy the emass_client yaml (eMASSRestOpenApi-vx.xx.yaml) specification file from the cloned emass_client repo in the dev root directory
   - Updates to the specification file is done in this directory
4. In the template root directory place the generator configuration files found in the [emass_client repo - templates](https://github.com/mitre/emass_client/tree/main/src/openapi/templates):
   - ruby-generator-config.json
   - python-generator-config.json
   - typescript-generator-config.json
5. Copy the logic-less templating mustache files (from the emass_client repo) to the appropriate directory (template/ruby to local/ruby, etc)
   - These files may need to be updated based on the new logic-less mustache files generated from the [OpenApi Generator](client-generationg-resources)
6. Generate each client codebase using docker [Generate Clients](generate-clients)
   - Docker will use the latest OpenAPI Generator to generate the clients.


>[!NOTE]
> This dev environment is used to generate the clients source code based on the new or updated eMASS API specificaiton and the OpenAPI generator being used
> Use Docker to generate the clients codebase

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
Use Docker to generate the clients, run the commands in the directory where the /local path is set [see Local Directory Structure](local-directory-structure)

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

<img align="center" width="650" height="825" src="https://github.com/user-attachments/assets/5fa59e61-bf00-4262-9a94-bb375e346a3f">
