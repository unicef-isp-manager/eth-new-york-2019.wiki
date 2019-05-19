## geo json 
country, lat & long of each school
```
country_code: CD
datasource: CD-UNICEF-0-OSM-0.csv
lat: -3.0575278
lon: 29.1160833
name: Ecole primaire Kakenge
type_connectivity: 3G
created_at: 2019-02-19T23:09:22.540Z
updated_at: 2019-02-19T23:09:22.542Z
id_0: 63
id_1: 8
id_2: 33
id_3: 124
```
need:
```
IP address: 
```

## donations 

saved in contract
```
country:
amount:
date:
msgSender:
```

## service monitoring

ping of IP of each school - once per hour -> bool : log in contract or db
lite.ip2location.com has all IP addresses in Africa. Need just the ones that are schools. 

wireshark - count requests per school per day. Has to be installed on one computer in each school, and set to send filtered reports to a server.

