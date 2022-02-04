# GOV.UK Sign-on Integration

The [GOV.UK Sign-on application](https://docs.publishing.service.gov.uk/repos/signon.html) an OAuth2 based single sign on for the GOV.UK publishing service.

## [Draft] Context

- We would like to avoid creating our own authentication system if possible
- GOV.UK Sign-on is likely used by our target users already (e.g. people who publish content on GOV.UK)
- etc

## February Spike - Integration with Rails/XGov designer

### Questions to answer

- How do we onboard a new service with the GOV.UK publishing platform
- How easy is it to onboard new users to GOV.UK sign-on
  - How easy is it to onboard _existing_ users to our service on GOV.UK Sign-on
- How can we interact with our Forms API using the authenticated user

### Work done

- Created a new management interface prototype
  - https://github.com/alphagov/forms-management-prototype
- Created a new application on GOV.UK Sign-on's integration environment
- Used credentials from Sign-on with the [`gds-sso` gem](https://github.com/alphagov/gds-sso) to integrate with sign-on
- Used the logged in user to create a JWT token to interact with our API
