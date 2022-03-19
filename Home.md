Welcome to the Cowin-Vaccination-Utility wiki!

The below details demonstrate the usage of this spring boot application.

POST URL: http://localhost:8080/vaccinationCenters

Request Body:
{
	"pinCode":"400615",
	"date":"25-03-2022"
}
![image](https://user-images.githubusercontent.com/83866548/159125645-d30bd1c1-956e-4127-806b-22142d9650e6.png)


Response Body:
{
    "sessions": [
        {
            "center_id": 703238,
            "name": "TMC P Somani Health Clinic",
            "address": "Office No. 6 7 First Floor Tropical Lagoon Morning Glory Near Anand Nagar Bus Depot Anand Nagar Ghodbunder Road Thane (w Road Kavesar Thane Maharashtra",
            "state_name": "Maharashtra",
            "district_name": "Thane",
            "block_name": "Thane Municipal Corporation",
            "pincode": 400615,
            "from": "09:00:00",
            "to": "15:00:00",
            "lat": 19,
            "long": 72,
            "fee_type": "Paid",
            "session_id": "e7152106-7050-4f02-8d86-ab7999e3f648",
            "date": "25-03-2022",
            "available_capacity": 60,
            "available_capacity_dose1": 20,
            "available_capacity_dose2": 20,
            "fee": "780",
            "min_age_limit": 18,
            "max_age_limit": 44,
            "allow_all_age": false,
            "vaccine": "COVISHIELD",
            "slots": [
                "09:00AM-10:00AM",
                "10:00AM-11:00AM",
                "11:00AM-12:00PM",
                "12:00PM-03:00PM"
            ]
        },
        {
            "center_id": 703238,
            "name": "TMC P Somani Health Clinic",
            "address": "Office No. 6 7 First Floor Tropical Lagoon Morning Glory Near Anand Nagar Bus Depot Anand Nagar Ghodbunder Road Thane (w Road Kavesar Thane Maharashtra",
            "state_name": "Maharashtra",
            "district_name": "Thane",
            "block_name": "Thane Municipal Corporation",
            "pincode": 400615,
            "from": "09:00:00",
            "to": "15:00:00",
            "lat": 19,
            "long": 72,
            "fee_type": "Paid",
            "session_id": "a65b1e32-a9db-4b4b-b334-3e4068f56265",
            "date": "25-03-2022",
            "available_capacity": 60,
            "available_capacity_dose1": 20,
            "available_capacity_dose2": 20,
            "fee": "1410",
            "min_age_limit": 15,
            "allow_all_age": true,
            "vaccine": "COVAXIN",
            "slots": [
                "09:00AM-10:00AM",
                "10:00AM-11:00AM",
                "11:00AM-12:00PM",
                "12:00PM-03:00PM"
            ]
        }
    ]
}
