## General
* The cluster uses only the default namespace. Usually deployments should be separated by responsibility/team etc.
* All services communicate over http, no TSL for this implementation.
* No abstraction of the server functionality and request handling.
* All passwords are stored and transmitted in plain text. 
* Error handling should be abstracted
* Response format should be standardized
* There is no resilience. Maybe a queue manager with retry functionality for requests inside the cluster.

## Password score service
* For the password score calculation, the repeating characters check, I just took the code as it was in the example as I didn’t understand the goal of the check as it was implemented. I only cleaned it up. [ https://www.uic.edu/apps/strong-password/js/strong-password.js ]
* Password score gives +2 for strong passwords as I consider one extra requirement fulfilled.

## Password reused in the last 10 calls service
* There is no session identifier, the service checks the given password against the last 10 global calls. 
* Storage is not optimized. Simple text file is used as storage.

## Password is in the weak passwords list
* The list should be cached locally (db or memory) and updated periodically, if after polling we identify a new version.
Frontend service
* Microservices URLs should be properly handled not hard coded where they are used.
