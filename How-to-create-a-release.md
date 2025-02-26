# Pre-Release
Making necessary updates to the emass_client based on eMASS API specifications

## Create a Branch
 * Branch from the main
 * Create a pull request (PR)
 * Clone the PR locally

## Make Updates to API Specification
* Make the necessary code updates to the eMASS API specification file
  * eMASSRestOpenApi.yaml
## Update the Packages Version
* Make the necessary changes (update the version field) of the clients generation configuration files:
  * Ruby (`src/openapi/templates/ruby/ruby-generator-config.json`)
  * Typescript(`src/openapi/templates/typescript/typescript-generator-config.json`)
  * Python (`src/openapi/templates/python/python-generator-config.json`)

## Generate Clients using OpenAPI Generator via Docker
Run the OpenAPI Generator using Docker to test how the github workflow [generate-clients.yml](https://github.com/mitre/emass_client/blob/main/.github/workflows/generate-clients.yml) action will behave.

### To install use:
```sh
docker pull openapitools/openapi-generator-cli
```
### To test use:
To run, we need to bind a local directory to the docker via the -v option.<br>
The following example mounts the directory `local` located in the current directory (where docker is started). For further information see [Update `emass_client` with New API Specification](https://github.com/mitre/emass_client/wiki/Update-%60emass_client%60-with-New-API-Specification)<br>
The bound directory is used for all input/output content to include the API specification file, the templates (-t) and the configuration (-c) files.

```sh
docker run --rm -v %cd%/local:/local openapitools/openapi-generator-cli generate -i local/eMASSRestOpenApi-v3.11.yaml -g python -t local/templates/python/mustache -c local/templates/python_config.json -o /local/out/python/mustache
```
Where:
* -t Directory where the modified templates are locate
* -c The configuration file (defines the packages name, version, and other settings)
* -i The API specification file (.yaml)
* -o The output directory

The above example generates a python client based on the `eMASSRestOpenApi-v3.11.yaml` API specification, and uses the json and mustache configuration files located in the templates directory. See the [OpenAPITools](https://github.com/OpenAPITools/openapi-generator/) for details.

Once the clients are generated and verified that they contain the new API specification modifications it is safe to push and merge the PR

## Push and Merge the PR
* Push the updates to the working branch
* Merge the working branch with main branch
* Ensure that all of the GitHub actions pass

**Note** Changes to the API specifications file forces the generation of the clients API code (`ruby`, `typescript`, and `python`) when merging with the main branch.

# Release
* Go to the [Releases page](https://github.com/mitre/emass_client/releases) 
* Click on the `Draft a new release` button
![image](https://user-images.githubusercontent.com/13986875/191619000-6169ad88-a5fe-42d8-b874-028118a9f579.png)

* Create the Tag number (release version)

![image](https://user-images.githubusercontent.com/13986875/191619258-bcc4101b-7394-4cc9-8f8a-79c3286a72d1.png)

* Add the release tile (match the tag version number)

![image](https://user-images.githubusercontent.com/13986875/191619485-93518d0c-95b9-4e07-86e6-33ab5b13a2ca.png)

* Add the release notes, use the following header:
    ## 🆕What's New
      - [Add text here]

* Ensure the `Set as the latest release` option is selected

![image](https://github.com/mitre/emass_client/assets/13986875/54a24d66-b313-48fd-aee1-5d5b218e2029)

* Click the `Publish release` button

![image](https://github.com/mitre/emass_client/assets/13986875/e9440a25-993e-4132-b72a-5baf8bd13ece)

**Note** A release action fires the Build and Release of the API clients (`ruby`, `typescript`, and `python`) executable to the appropriate registries. These are the same clients that were generated previously locally.

# Post-Release
* Verify that the following emass_client packages were generated and release to the appropriate registries:
  * [RubyGems](https://rubygems.org/gems/emass_client)
  * [NpmRegistry](https://www.npmjs.com/package/@mitre/emass_client)
  * [PyPi](https://pypi.org/manage/project/emass-client-api/releases/)
* Verify that the [latest release version](https://github.com/mitre/emass_client/releases) is the one just created 