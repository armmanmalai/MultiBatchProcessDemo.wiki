Welcome to the MultiBatchProcessDemo by JobBroker

Introduction
For batch application we have the 1 problem occur when you deploy at HA server you batch will run on 2 or 3 node and will produce the error to your system.
By the way we have some solution to solve this problem.

for this example we build jobBroker service and use this for centralize to lock job can not be run in same time.

Run Testing
java -jar BatchHa-0.0.1-SNAPSHOT.jar --server.port=8080
java -jar BatchHa-0.0.1-SNAPSHOT.jar --server.port=8081
java -jar BatchHa-0.0.1-SNAPSHOT.jar --server.port=8082

