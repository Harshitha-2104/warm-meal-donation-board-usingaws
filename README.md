# Warm Meal Donation Board Using AWS

A serverless web application for posting and claiming food, blanket, and warm-clothing donations. The project uses Amazon Cognito for authentication and an Amazon API Gateway endpoint backed by AWS services for storing donations and sending email alerts.

**Project Name:** Warm Meal Donation Board
**Tagline:** Post what you can spare. Claim what someone needs.
**Team:** Nyx Four (`BQC7VF`)

- Harsha Vardhini Lakshmi (`@harsha1013`)
- Hari Sesha Sriya Addala (`@sriyaaddala`)
- Bhagya Sudha Rama Sridevi Karri (`@sridevi44`)
- Harshitha Ganta (`@harshitha_21`)

**Live Demo:** https://main.d1o91e5yzmsh6b.amplifyapp.com
**API Endpoint:** https://ls10biq8ki.execute-api.ap-south-1.amazonaws.com/prod

## Features

- Create and verify a Cognito account with email
- Log in and log out
- Publish a donation with:
  - Category
  - Title
  - Quantity
  - Area or landmark
  - Contact number
- View live donations
- Claim an available donation
- Subscribe to email alerts for new donations
- Automatically refresh the donation list after posting or claiming
- Protect API access with Cognito JWT tokens
- Sort donations newest-first through the DynamoDB `byTime` GSI
- Prevent duplicate claims with an atomic DynamoDB `ConditionExpression`
- Escape server responses and render browser content through `textContent` to reduce XSS risk
- Keep AWS secret keys out of the repository

## Technology Stack

- **Frontend:** HTML, CSS, and JavaScript
- **Authentication:** Amazon Cognito
- **API:** Amazon API Gateway
- **Backend:** AWS Lambda
- **Database:** Amazon DynamoDB
- **Notifications:** Amazon SNS
- **Cognito SDK:** `amazon-cognito-identity-js`
- **Hosting:** AWS Amplify Hosting

## Key Behavior

- Donation categories are `Food`, `Blankets`, and `Warm clothes`.
- The `byTime` GSI retrieves donations from newest to oldest.
- Claim operations use DynamoDB condition validation equivalent to:

  ```text
  attribute_exists(donationId) AND #s = :a
  ```

- SNS alert publishing is non-blocking, so a successful donation post is not failed solely because an email notification cannot be delivered.
- The backend escapes returned user content, while the frontend renders donation fields using `textContent` rather than `innerHTML`.

## AWS Architecture

- AWS Amplify Hosting serves the static frontend.
- Amazon Cognito provides email/password sign-up, verification, login, and JWT tokens.
- Amazon API Gateway exposes a REST API protected by a Cognito authorizer.
- AWS Lambda processes donation, claim, and notification operations with Node.js.
- Amazon DynamoDB stores donations in the `Donations` table.
- The `byTime` DynamoDB GSI sorts donations newest-first.
- Amazon SNS publishes notifications through the `NewDonations` topic.

The page is entirely contained in `index.html`. It has no build step and does not require a Node.js package installation.

## How It Works

1. A user signs up and receives a verification code by email.
2. Cognito confirms the account and the user logs in.
3. The browser requests a Cognito ID token.
4. The browser sends that token in the `Authorization` header to API Gateway.
5. The backend API stores and retrieves donation records.
6. Posting a donation or subscribing a user can trigger notification behavior through SNS.
7. Available records can be claimed by an authenticated user.

## Prerequisites

- An AWS account
- A configured Amazon Cognito user pool and app client
- An API Gateway HTTP/API endpoint with the routes described below
- DynamoDB, Lambda, and SNS resources required by the backend
- A modern web browser

## Project Structure

```text
warm-meal-donation-board-usingaws/
|-- index.html
`-- README.md
```

## Running the Project Locally

The repository includes a configured demo deployment, so the application can be tested as-is if the AWS resources are active.

### Option 1: Open in a browser

Open `index.html` directly in a modern browser.

### Option 2: Use a local server

Using Windows Command Prompt:

```bat
cd C:\Users\ganta\warm-meal-donation-board-usingaws
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

A local server is recommended because it provides consistent browser behavior for authentication and API requests.

## Configuration

The public AWS values are defined near the bottom of `index.html`:

```javascript
const CONFIG = {
  API_URL: "https://ls10biq8ki.execute-api.ap-south-1.amazonaws.com/prod",
  USER_POOL_ID: "ap-south-1_j5RM2WmUK",
  CLIENT_ID: "3imt8rlchfvf7cv2knftsc8ep9",
};
```

Replace these values with the values from your own AWS deployment.

| Setting | Description |
| --- | --- |
| `API_URL` | Base URL of the deployed API Gateway stage |
| `USER_POOL_ID` | Region and Cognito user pool identifier |
| `CLIENT_ID` | Cognito app client identifier |

The Cognito user pool should allow email sign-up and provide email verification. The app client should allow the username/password authentication flow used by this page.

API Gateway must allow requests from the website origin using CORS and must authenticate requests with Cognito JWT authorizers where required.

## Expected API Routes

The frontend calls the following routes:

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/donations` | Retrieve all donation records |
| `POST` | `/donations` | Create a new donation |
| `POST` | `/donations/{donationId}/claim` | Claim a donation |
| `POST` | `/subscribe` | Subscribe the signed-in user's email to SNS alerts |

### Create Donation Request

```json
{
  "type": "Food",
  "title": "15 hot meal boxes",
  "quantity": "15 plates",
  "area": "Madhapur, Hyderabad",
  "contact": "9876543210"
}
```

The backend is expected to add fields such as a unique donation ID, status, owner, and claim information.

### Donation Response

```json
{
  "donationId": "example-id",
  "type": "Food",
  "title": "15 hot meal boxes",
  "quantity": "15 plates",
  "area": "Madhapur, Hyderabad",
  "contact": "9876543210",
  "status": "Available",
  "claimedBy": ""
}
```

`status` must be `"Available"` or `"Claimed"` so the frontend displays the correct badge and button state.

## AWS Setup Overview

For a new deployment:

1. Create a Cognito user pool.
2. Enable email sign-up and email verification.
3. Create an app client in the user pool.
4. Create a DynamoDB table for donation records.
5. Create Lambda functions for listing, posting, claiming, and SNS subscription operations.
6. Create an API Gateway API and add the routes listed above.
7. Configure Cognito authorization for protected routes.
8. Create an SNS topic for donation alerts.
9. Deploy the API to a stage such as `prod`.
10. Update `CONFIG` in `index.html` with the Cognito and API Gateway values.
11. Host `index.html` locally or on a static website host.

For production, enable HTTPS, configure explicit CORS origins, apply least-privilege IAM roles, and avoid storing unnecessary personal or contact information.

## Using the Application

### Sign Up

1. Select **Sign Up**.
2. Enter an email address and a strong password.
3. Open the verification email.
4. Select **Verify Code** and enter the received code.

### Log In

1. Select **Log In**.
2. Enter the verified email and password.

### Post a Donation

1. Select a category.
2. Enter a title, quantity, area, and contact number.
3. Select **Post Donation**.

The post will appear in **Live Donations**.

### Claim a Donation

Select **Claim this donation** on an available item. The status will change to claimed and the claim button will become disabled.

### Enable Email Alerts

Select **Get alerts**. Confirm the subscription through the email sent by SNS. Depending on the backend configuration, a confirmation email may be required before notifications begin.

## Security Notes

- Cognito user pool IDs and app client IDs are public configuration values, not secrets.
- Do not place AWS access keys or secret keys in `index.html`.
- Protect backend routes with Cognito authorizers or equivalent authentication.
- Claim donations atomically so two users cannot claim the same donation.
- Validate every API request in Lambda, even though the browser has form validation.
- DynamoDB and SNS operations should use Lambda execution roles with least-privilege IAM permissions.
- Use HTTPS for hosted production deployments.
- The frontend uses `textContent` when rendering donation data to reduce DOM XSS risk.

## AI Tools Disclosure

Gemini was used to assist with building this project, including implementation and documentation support.

## Troubleshooting

### Login succeeds but API requests fail

- Confirm that API Gateway is using the correct Cognito authorizer.
- Confirm that `USER_POOL_ID` and `CLIENT_ID` belong to the same region and deployment.
- Inspect the browser Network tab for the actual API response.

### CORS errors appear in the browser

- Configure API Gateway CORS for the exact website origin.
- Redeploy the API after changing CORS settings.
- Confirm that the API URL includes the correct stage, such as `/prod`.

### Verification email is not received

- Check the spam folder.
- Confirm that Cognito's email settings and sign-up attributes are configured correctly.
- If Cognito is using the AWS SES sandbox, verify the recipient address in SES.

### No donations load

- Confirm that the Lambda and DynamoDB resources are deployed.
- Verify that `/donations` is mapped to the GET method.
- Check API Gateway and Lambda logs in Amazon CloudWatch.

## Deployment to AWS Amplify or Static Hosting

This project can be hosted as a static site. Upload or connect the repository and use `index.html` as the application entry point. No build command or output directory is required.