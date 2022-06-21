## Overview
The pipeline interpreter is an utility tool developed by SmartCLIDE in an attempt to ease the migration of established projects that used an existing Continuous Deployment tool like Jenkins to the newer environment proposed by SmartCLIDE based on GitLab CI.

## Functionality
 The utility is invoked from the command palette within the IDE by searching for “convert”. The full command label is “SmartCLIDE: Convert Jenkins pipeline…”. 

![Convert Jenkins pipeline](https://user-images.githubusercontent.com/77740626/174760505-ce5eaa9b-5967-4a73-ae50-0f771ab490e8.png)

After launch, the utility will search for suitable files in the opened directory, and let the user choose the one to be converted.

![Select jenkinsfile](https://user-images.githubusercontent.com/77740626/174760314-d4dd3013-758e-4d6a-aa76-d4614039d55d.png)

The utility will then communicate with a backend service to actually carry out the conversion, and will generate the output file in the same location as the selected input file. The generated output file will be automatically opened in a new editor tab as soon as it is available.

### Remarks
It must be noted that due to the wildly differing approaches taken by the CD tools and the broad approach offered by the Jenkins ecosystem, there is no possibility of providing a reliable and 100% compatible conversion service. So this utility tool will only provide a best-effort conversion of a Jenkins declarative pipeline. Scripted parts will most likely be left out of the end result or will generate a non-valid block in the converted result. It is highly recommended to start a GitLab CI pipeline from scratch or use one of the provided templates (https://docs.gitlab.com/ee/ci/examples/). 

## Source code

The source code for this functionality can be found in the following repositories:
* Theia plugin - https://github.com/eclipse-researchlabs/smartclide-deployment-interpreter-theia
* Backend service - https://github.com/eclipse-researchlabs/smartclide-deployment-interpreter-service
