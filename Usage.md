1. Clone https://github.com/mapteb/aws-lambda-apigateway-sample2.git
2. mvn package 
   (that should create target/example-1.0.0.jar)
3. Login to: https://console.aws.amazon.com
4. Services/IAM/Roles - [Create Role], say, "onerole"
5. Services/Lambda - [Create function], say, "onefn"
6. -> onefn
7. In the "Designer" panel select the large onefn button (just above the Layers button).
   The "Function code" panel should now be visible just below the "Designer" panel.
8. In the "Function code" panel:<br/>
   Code Entry Type: Upload a zip or jar file<br/>
   Runtime: Java 8<br/>
   Handler: example.Hello::handleRequest<br/>
   Function package: [Upload]<< select target/example-1.0.0.jar >><br/>

8. 
