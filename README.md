# Serverless Web App on AWS (Amplify + API Gateway + Lambda + DynamoDB)

This project follows along with a [YouTube tutorial series](https://www.youtube.com/watch?v=7m_q1ldzw0U&list=PLwyXYwu8kL0wMalR9iXJIPfiMYWNFWQzx) on building a serverless web application using AWS services.  
It demonstrates deploying a simple static frontend with a backend API that stores data in DynamoDB.

## Architecture

### Diagram

![AWS Serverless Architecture](./aws_serverless_architecture.png)

### ASCII View

```
           +------------------+
           |   AWS Amplify    |
           | (Static Hosting) |
           +------------------+
                    |
                    v
           +------------------+
           |  API Gateway     |
           |  (REST API)      |
           +------------------+
                    |
                    v
           +------------------+
           |     Lambda       |
           |  (Function Code) |
           +------------------+
                    |
                    v
           +------------------+
           |   DynamoDB       |
           |   (NoSQL DB)     |
           +------------------+
```

- **AWS Amplify Hosting** – hosts the frontend web app.  
- **API Gateway** – exposes HTTP endpoints.  
- **Lambda** – serverless compute that processes requests.  
- **DynamoDB** – persistent data storage.  

## Deployment Steps

1. **Frontend (Amplify Hosting)**
   - Used the AWS Amplify console to create a new app.  
   - Uploaded the frontend build files directly via drag-and-drop (no GitHub connection).  
   - Amplify automatically provisioned hosting and served the static files through its managed CDN. 

2. **Backend API**
   - Created an **API Gateway REST API**.  
   - Defined a `POST /items` endpoint (example from tutorial).  
   - Integrated the endpoint with a **Lambda function**.  

3. **Lambda Function**
   - Wrote a simple handler in Python (Node.js also works).  
   - Function received API Gateway requests and wrote items to DynamoDB.  
   - Deployed using the Lambda console with IAM execution role.  

4. **Database**
   - Created a DynamoDB table with a primary key (`id`).  
   - Configured on-demand capacity (pay-per-request).  
   - Granted the Lambda function `PutItem` and `GetItem` permissions via IAM.  

5. **Testing**
   - Deployed the stack.  
   - Sent requests to the API Gateway endpoint from the frontend.  
   - Verified items appeared in DynamoDB.  

## Cost Estimate

At demo/tutorial scale (light traffic, small storage), this project costs **≈ $1–2 per month** in EU (London).  
Costs scale mainly with **API Gateway requests**, **Amplify bandwidth**, and **DynamoDB read/write volume**.

## Clean-Up

To avoid charges:
- Delete the Amplify app in the AWS Amplify console.  
- Delete the API Gateway API.  
- Delete the Lambda function.  
- Delete the DynamoDB table.  
- Remove IAM roles/policies created for the function.  

---

## Credits

This project was built by following along with the YouTube tutorial series:  
👉 [Build a Full Stack Serverless App with AWS](https://www.youtube.com/watch?v=7m_q1ldzw0U&list=PLwyXYwu8kL0wMalR9iXJIPfiMYWNFWQzx)

---

✅ **Proof of Deployment:**  
This README documents the resources I deployed and tested while following the tutorial.  
