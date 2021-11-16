# Software Under Test
[Service site API](https://github.com/OGYH-Team/ogyh-backend/blob/main/app/routers/service_site.py)   
[`app/routers/service_site.py`](https://github.com/OGYH-Team/ogyh-backend/blob/main/app/routers/service_site.py)

# Covering Iteration 
[Sprint 3](https://github.com/OGYH-Team/ogyh-document/wiki/Sprint-3)          
[Sprint 4](https://github.com/OGYH-Team/ogyh-document/wiki/Sprint-4)  

# Test Tools
* Python unittest
* FastAPI TestClient
* requests_mock   
* coverage

# Test Schedule
Start date: Thursday 11 Nov 2021  
Finish date: Sunday 14 Nov 2021

# Entry/Exit Criteria
Entry: The service site router has been implemented and is fully functional     
Exit: All test cases should pass and must reach at least 80% coverage


# What to test
1. Service site information can be created from the API
* Test insert service site with a valid request body
* Test insert service site with an invalid request body

2. Service site information can be retrieved from the API
* Test retrieve all service site information
* Test retrieve specific service site information
* Test retrieve invalid service site information   

3. Service site information can be updated from the API
* Test update service site information with a valid request body
* Test update service site information with an invalid request body

4. Service site information can be deleted from the API
* Test delete valid service site 
* Test delete service site that haven't been created
* Test delete invalid service site id

