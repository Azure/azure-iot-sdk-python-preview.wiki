# Welcome to the Azure IoT for Python wiki!

This wiki will contain long-form documents related to implementation, design, and motivation surrounding the Azure IoT Python codebase written by the maintainers.

## Convention Notes
- [Use of callbacks](./callbacks)


## Implementation Notes
- [Asynchronous APIs Leveraging Synchronous Code](./Async)

## Testing Notes
- [Basics of unit-testing](./unittesting_basics)
- [Unit-testing with asynchronous code](./unittesting_async)
- [Unit-testing with AbstractBaseClasses](./unittesting_abc)
- [Advanced pattern: Shared tests through inheritance](./unittesting_inheritance)
- [Advanced pattern: Ensuring equal coverage between parallel sync/async APIs](./unittesting_abstract_testclass)
    * Coming soon
- [Advanced pattern: Mocking APIs that accept callbacks](./unittesting_callback_mock)
    * Coming soon

## Maintenance Notes
- [The Azure IoT Namespace Package (azure-iot-nspkg)](./nspkg)
- [Releasing packages on PyPi](./release)