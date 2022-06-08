# Overview
The performance test generator is a plugin for the Theia IDE that allows developers generate performance tests and integrate them into the GitlabCI pipeline, so that they can be run periodically and frequently. The repository of the plugin is included in [eclipse-researchlabs](https://github.com/eclipse-researchlabs) in the [Performance test generation plugin](https://github.com/eclipse-researchlabs/smartclide-perftestgen-theia).

Following the idea of fostering best and modern practices, the plugin foster an "API first" approach for services. It takes an existing API descriptor, written following the OpenAPI standard, and creates a base test suite composed of at least one test case per endpoint described in the document. The tests are generated in plain JavaScript, in an attempt to ease the development, and tied to the performance testing tool called "[K6](https://k6.io)".
# Functionality
The functionality is invoked from the Command Palette, by simply searching for "performance". The complete label of the functionality is "SmartCLIDE: Generate performance test script...". It will search the workspace for files with extensions JSON or YAML, so that the user can choose the file that contains the API description to be used for the test generation. 

Next the user will have to provide a desired output folder for the test file relative to the root folder of the current project. The functionality suggests one by default.

Finally, the user will be given the option to add a default configuration for adding a performance test stage to an existing GitlabCI pipeline descriptor file.

The tool will generate a single test file with all the test cases needed to test the API, as per the descriptor document. However, it is important to note that the generated tests contain only a guess of the values that each method in the API could take, which means that they will probably not be correct. So it is needed that the developer modify, correct and adapt the test cases in order for them to be actually correct and usable. In the same way, the configuration generated for Gitlab might need to be adjusted to the needs of the testing. Please, refer to [K6 documentation](https://k6.io/docs/testing-guides/api-load-testing/) for extended info.

The end results of these test can be seen in the Gitlab merge request page, as indicated by the documentation in the [Gitlab page](https://docs.gitlab.com/ee/user/project/merge_requests/load_performance_testing.html)