# Web API
Once the Admin Portal is set up and running the following web URLs will enable you to access the portals' built in web API.

| URL | API Method | Purpose |Additional Information |
|-----|:----------:|---------|------------------------|
| [http://127.0.0.1:8000/api/stops](http://127.0.0.1:8000/api/stops)         |GET| Retrieves details of all stops in JSON format        | N/A
| [http://127.0.0.1:8000/api/stops/{id}](http://127.0.0.1:8000/api/stops/{id}) |GET| Retrieves details of a single stop in JSON format.   | ID has to be manually input. It is the ID value from the database table `stops`
| [http://127.0.0.1:8000/api/trails](http://127.0.0.1:8000/api/trails)         |GET| Retrieves details of all trails in JSON format     | N/A
| [http://127.0.0.1:8000/api/trails/{id}](http://127.0.0.1:8000/api/trails/{id}) |GET| Retrieves details of a single trail in JSON format | ID has to be manually input. It is the ID value from the database table `trails`
| [http://127.0.0.1:8000/api/trailstops/{id}](http://127.0.0.1:8000/api/trailstops/{id}) |GET| Retrieves details of all stops associated with a single trail in JSON format | ID has to be manually input. It is the ID value from the database table `trails`
