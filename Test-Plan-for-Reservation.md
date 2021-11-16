## Software Under Test

[`app/routers/reservation.py`](https://github.com/OGYH-Team/ogyh-backend/blob/main/app/routers/reservation.py)

## Covering Iteration
* [Sprint 1](https://github.com/OGYH-Team/ogyh-document/wiki/Sprint-1)    
* [Sprint 2](https://github.com/OGYH-Team/ogyh-document/wiki/Sprint-2)   
* [Sprint 4](https://github.com/OGYH-Team/ogyh-document/wiki/Sprint-4)  

## Test Tools

• Python unittest

• FastAPI TestClient

• Requests_mock

• Coverage

## Test Schedule

| Start Date | End Date |
| ---------- | -------- |
| Sunday 14 Nov 2021 | Tuesday 16 Nov 2021 |

## Entry/Exit Criteria

**Entry**: The reservation router can interact with the Government API.

**Exit**: All test cases should pass and must reach at least 80% coverage

## What to test

1. Reservation information can be retrieved from API
* Test fetch all reservation data from the API
* Test fetch all reservation data from the API using paginator to limit the result to 10
* Test fetch all reservation data from the API using paginator to limit the result by a negative number
* Test fetch all reservation data from the API using paginator to limit the result to 10
* Test fetch specific reservation data from the API
* Test fetch specific reservation data from the API using invalid citizen_id
* Test fetch specific reservation data from the API using invalid site_id
* Test fetch all reservation data from the API using invalid site_id
* Test fetch all reservation data from empty service site using the API 