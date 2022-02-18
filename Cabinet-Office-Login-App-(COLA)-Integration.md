# Cabinet Office Login App (COLA) Integration

The Cabinet Office Login App is an authentication service for use with services that require authentication to access. 

## [Draft] Context

- We require a login for GOV.UK Forms
- Don't want to create a new login
- COLA is used to control access to some cabinet office applications 

## February 2022 - Spike integration

### Questions to answer

- How do we onboard a new service with COLA
- How easy is it to onboard new users to COLA
- How can we interact with our Forms API using the authenticated user

### Work done

- Created a new branch on the management interface prototype
  - https://github.com/alphagov/forms-management-prototype
- Deployed that branch to GOV.UK PaaS
- Got the COLA team to set up the proxy for our service
- Tested logging in to our service using COLA

Once we had logged in, we could see that a cookie was set which contained a JWT token with the information passed to us that was stored inside AWS Cognito.

### Answers

- **How do we onboard a new service with COLA?**
  - AWS CloudFront public and origin URLs configured in front of service
  - Lambda@Edge JWT checker deployed
  - Amazon Cognito user pool created for the service
  - Service admins identified and added to user pool
- **How easy is it to onboard new users to COLA**
  - Service admins can create new users in the user pool
- **How can we interact with our Forms API using the authenticated user**
  - Once we have integrated, the users email is stored in the JWT token we obtain from COLA, we just need the key it was signed with to verify it. In theory, we could just pass this same token onto our API and use COLA as the authentication for both, or use the COLA token as the basis for generating our own JWT to interact with the API.

### Summary of findings

- Once integrated, COLA works pretty seamlessly for the user when logged in. However the process to login is a little cumbersome using at least an email magic link (+ text in some cases) rather than a password. 
- The cookie JWT that is provided by COLA is robust enough for what we'd want to do, though permission management would need to be handled by our own service
- It's possible that we'd have to set up and manage our own instance of COLA rather than use the existing one
