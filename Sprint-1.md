## Sprint 1 Plan 
**Goal** a working API can send a GET request to fetch users' registration data then arrange them for the vaccination queue. In addition, API can send valid queue information after updating queue change from any update request. **Working duration** is between 11 Oct - 18 Oct.

## Features
1. API can fetch a user's registration data.
2. API can arrange the vaccination queue from registration data.
3. API can update queue change according to queue cancellation and priority change.
4. API can send valid queue information.

## Tasks
All task is recorded on [Project Board for Sprint 1](https://ogyh.atlassian.net/jira/software/projects/OGYH/boards/1).

## Evaluation Criteria
1. All unit tests pass.

## Retrospective
- What we have done?
  - API can send the GET request to fetch a user's registration data
  - API can separate users' registration data by their service provider
  - API can show users in specific service provider.
- What could be improved?
   - We start the project late due to setup the dependency and docker.
   - Need to do the code review faster so we can close the pull request in time.