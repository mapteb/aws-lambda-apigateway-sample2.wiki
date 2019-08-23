1. Clone https://github.com/mapteb/aws-lambda-apigateway-sample2.git
2. mvn package 
   (that should create target/example-1.0.0.jar)
3. Login to: https://console.aws.amazon.com
4. Services/IAM/Roles - [Create Role], say, "onerole" (for this Hello World function the Permission etc. can be skipped)
5. Services/API Gateway - Click [Create API] and select "REST/New API/API_name:oneapi/Endpoint_Type:regional" and
   click [Create API]
   Select oneapi/Resources in the left menu and click [Actions] and select:
   Create Method
   
6. Services/Lambda - click [Create function] button and select these options:
   Function Name: onefn
   Runtime: Java 8
   Click [Create function]
7. In the Functions view panel select onefn
8. In the "Designer" panel select the large onefn button (just above the Layers button).
   The "Function code" panel should now be visible just below the "Designer" panel.
9. In the "Function code" panel select the following options:<br/>
   Code Entry Type: Upload a zip or jar file<br/>
   Runtime: Java 8<br/>
   Handler: example.Hello::handleRequest<br/>
   Function package: [Upload]<< select target/example-1.0.0.jar >><br/>
   Click on the [Save] button in the top right of the sceen.
9. In the "Execution role" (directly below the "Function code" panel) select the following options:
   Use an existing role
   onerole << which was created in step#4 above >>
10. In the "Designer" panel click [Add trigger] and select "API Gateway". 
    In the "Trigger configuration" panel select:
    API: 
    
