The task is to build **four simple microservices** and wire them up in a Kubernetes cluster, e.g. using https://minikube.sigs.k8s.io/docs/start/. 
 
1. The first microservice provides a simple web interface and allows the entry of a password. (A simple HTML form is sufficient.) 
This password is sent to all the other microservices and the responses are displayed on this HTML page. (No styling needed.)
 
2. The second microservice receives a password, calculates its strength and sends the score back to the caller. 
Please implement this from scratch. (See https://www.uic.edu/apps/strong-password/ for an example how to calculate the password strength.)
 
3. The third microservice receives a password, checks if the last 10 calls contained the same password and sends this information back to the caller.
 
4. The fourth microservice receives a password, checks if the password matches a password on a common password list on the Internet and sends this information back to the caller. (Simple text file with one password per line. Use https://pwlist.cfapps.eu10.hana.ondemand.com/passwords.txt)
 

Here is a list of implementation pitfalls [Implementation pittfalls](https://github.com/dragos-ciobanu/pwd-k8s-test/wiki/Pitfalls-of-the-implementation)
