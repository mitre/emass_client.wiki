# Pre-Release
* Make the necessary code updates to the eMASS API specification file
  * eMASSRestOpenApi.yaml
* Make the necessary changes (update the version) to the clients generation configuration files:
  * Ruby (`src/openapi/templates/ruby/ruby-generator-config.json`)
  * Typescript(`src/openapi/templates/typescript/typescript-generator-config.json`)
* Merge the working branch with main branch
* Ensure that all of the github action pass

**Note** Changes to the API specifications file will generated the clients API code (`ruby` and `typescript`) when merging with the main branch.

# Release
* Go to the [Releases page](https://github.com/mitre/emass_client/releases) 
* Click on the `Draft a new release` button
![image](https://user-images.githubusercontent.com/13986875/191619000-6169ad88-a5fe-42d8-b874-028118a9f579.png)

* Create the Tag number (release version)

![image](https://user-images.githubusercontent.com/13986875/191619258-bcc4101b-7394-4cc9-8f8a-79c3286a72d1.png)

* Add the release tile (match the tag version number)

![image](https://user-images.githubusercontent.com/13986875/191619485-93518d0c-95b9-4e07-86e6-33ab5b13a2ca.png)

**Note** A release action fires the Build and Release of the API clients (`ruby` and `typescript`) executable to the appropriate registries.

# Post-Release
* Verify that the following emass_client packages were generated and release to the appropriate registries:
  * [RubyGems](https://rubygems.org/gems/emass_client)
  * [NpmRegistry](https://www.npmjs.com/package/@mitre/emass_client)
* Verify that the [latest release version](https://github.com/mitre/emass_client/releases) is the one just created 