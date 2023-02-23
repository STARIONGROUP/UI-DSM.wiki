# UI-DSM

The UI-DSM web application is used to review an ECSS-E-TM-10-25 model. The web application is designed to review ECSS-E-TM-10-25 models designed in COMET. The App enables the reviewer to view the model and to search and filter it to find specific information in the model. The reviewer is guided though the review objectives and tasks that each have associated starting views of the model. Finally the UI-DSM web app enables commenting and has some review management functions. 

## Installation

The web application will be distributed using docker containers and docker-compose.

`docker compose -f docker-compose.yml up -d`


## Build Status

GitHub actions are used to build and test the libraries

Branch | Build Status
------- | :------------
Master | ![Build Status](https://github.com/RHEAGROUP/UI-DSM/actions/workflows/CodeQuality.yml/badge.svg?branch=master)
Development | ![Build Status](https://github.com/RHEAGROUP/UI-DSM/actions/workflows/CodeQuality.yml/badge.svg?branch=development)

# CodeCov - Code Coverage

Branch      | Build Status
----------- | ------------
Master      | [![codecov](https://codecov.io/gh/RHEAGROUP/UI-DSM/branch/master/graph/badge.svg?token=2kfZrIOUtI)](https://codecov.io/gh/RHEAGROUP/UI-DSM)
Development | [![codecov](https://codecov.io/gh/RHEAGROUP/UI-DSM/branch/development/graph/badge.svg?token=2kfZrIOUtI)](https://codecov.io/gh/RHEAGROUP/UI-DSM)

# License

The UI-DSM application is provided to the community under the Apache License 2.0.