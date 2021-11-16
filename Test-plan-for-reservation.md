## Software Under Test

[`app/routers/reservation.py`](https://github.com/OGYH-Team/ogyh-backend/blob/main/app/routers/reservation.py)

## Covering Iteration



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

**Entry**: The reservation router can interacted with the Government API.

**Exit**: All test cases should pass and must reach at least 80% coverage

## What to test

1. Reservation information can be retrieved from API
> * Test fetch reservation data from the API
> * Test fetch reservation data by service site name

2. Reservation information can be cancelled according to citizen_id
> * Test cancel user's reservation data from the API

3. Reservation information can be updated according to citizen_id
> * Test patching reservation data to their citizen_id