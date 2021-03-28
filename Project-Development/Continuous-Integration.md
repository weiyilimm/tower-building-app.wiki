# What is CI?

- It is Continuous Integration
- It is very convenient and saves a lot of time for the developer
- It automatically do a specific stuff when every commit push to master 

## What is in the CI?
- Configured in `.gitlab-ci.yml
- 3 stages
- `Test->Build->Deploy`

## Heroku username & password
- uni.builder17@gmail.com
- UniPSD#17Builder

## What is test?
- Use to check whether Heroku's PostgreSQL is working or not
- All the database credentials can be viewed in [HERE](https://data.heroku.com/datastores/57f58b0a-5d27-4292-95cd-eadd01859eaa#administration)
- It uses the docker runner which already been installed into the virtual machine

## What is build?
- Use to run the test written in SpringBoot framework
- All the tests are written in the `TowerBuildingSpringUnitTests.java`, for more details it can be seen in [Here](https://stgit.dcs.gla.ac.uk/tp3-2020-CS17/cs17-main/-/wikis/Project-Development/Testing)
- It is required to use Maven to build it before running the test
- Docker has built-in maven feature which can be seen from [HERE](https://hub.docker.com/_/maven)
- If one single test fails, the build will fail