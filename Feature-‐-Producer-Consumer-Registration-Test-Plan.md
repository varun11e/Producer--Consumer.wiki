# Producer–Consumer Registration Service

## Contents

- [Test Plan](#test-plan)
- [Feature Details](#feature-details)
  - [Why (Purpose & Business Value)](#why-purpose--business-value)
  - [What We Are Building](#what-we-are-building)
- [Test Environments / Test Data Requirements](#test-environments--test-data-requirements)
  - [Test Data](#test-data)
- [High Level Scenarios](#high-level-scenarios)
- [Impacted Entities](#impacted-entities)
- [Testing Scenarios Planned](#testing-scenarios-planned)
  - [Positive Scenarios](#positive-scenarios)
  - [Negative Scenarios](#negative-scenarios)
  - [Error & Exception Handling](#error--exception-handling)
  - [Business Use Cases](#business-use-cases)
  - [Risks](#risks)
  - [Unit Testing](#unit-testing)
  - [Functional Testing](#functional-testing)
  - [Integration Testing](#integration-testing)
  - [Performance Testing](#performance-testing)
  - [Security Testing](#security-testing)
- [Restart Recovery Testing](#restart-recovery-testing)
- [TestRail Links](#testrail-links)
- [Sustainable Test Automation](#sustainable-test-automation)
- [Smoke Testing of Feature](#smoke-testing-of-feature)
- [Known Issues](#known-issues)

## Test plan

| **Position** | **Name** | **Sign-off** | **Date** | **Comments / Reviewed** |
|---|---|---|---|---|
| Product Manager |  |  |  |  |
| Team Architect |  |  |  |  |
| Feature Champion |  |  |  |  |
| QA Lead / Manager |  |  |  |  |
| Test Champion |  |  |  |  |

## Feature Details: Producer–Consumer Registration Service

**Status:** Active

### Why (Purpose & Business Value)

- Provide a self-service mechanism for users to register as a Producer or Consumer of labeled data streams.
- Ensure only verified users can become active through email OTP verification.
- Prevent duplicate Producer and Consumer registrations.
- Allow Producers to run for a controlled and predefined period.
- Automatically stop Producers after their configured duration.
- Allow Consumers to automatically stop after consuming their required quantity.
- Provide live visibility into active Producers and Consumers.
- Ensure active Producers and Consumers recover correctly after application restart.
- Provide OTP-protected Producer deletion.
- Ensure invalid inputs and system failures are handled appropriately.

### What We Are Building

- Producer registration using name, email, label and `runForMinutes`.
- Consumer registration using name, email, label and required quantity.
- Email OTP verification.
- Unique name and email enforcement.
- RabbitMQ-based message publishing and consumption.
- Time-bound Producer execution.
- Automatic Consumer completion after required quantity is consumed.
- OTP-protected Producer deletion.
- Active Producer and Consumer count APIs.
- Restart recovery.
- Input validation and error handling.
- Frontend registration, verification, monitoring and deletion flows.

## Test Environments/test data requirements

**Environment:** Local

- Spring Boot application
- MongoDB
- RabbitMQ
- Gmail SMTP
- Swagger / Postman
- Frontend web application

### Test data

- Unique Producer names
- Unique Consumer names
- Unique email addresses
- Valid and invalid email addresses
- Valid and invalid labels
- Positive, zero and negative Producer durations
- Positive, zero and negative Consumer quantities
- Valid, invalid and expired OTP values

## High level scenarios

### Producer Registration

- [x] Register Producer with valid details.
- [ ] Receive OTP through email.
- [ ] Verify OTP.
- [ ] Producer becomes active.
- [ ] Producer starts publishing messages.
- [ ] Producer automatically stops after configured duration.
- [ ] Producer can be deleted using delete OTP.

### Consumer Registration

- [ ] Register Consumer with valid details.
- [ ] Receive OTP through email.
- [ ] Verify OTP.
- [ ] Consumer becomes active.
- [ ] Consumer consumes matching labeled messages.
- [ ] Consumer stops after required quantity is reached.

### Restart Recovery

- [ ] Active Producer resumes after application restart when time remains.
- [ ] Expired Producer does not resume after restart.
- [ ] Consumer resumes from previously stored quantity.
- [ ] Completed Consumer does not restart.

## Impacted entities

### Backend

- `ProducerEntity`
- `ConsumerEntity`
- `RegistrationService`
- `OtpService`
- `EmailService`
- `ProducerManager`
- `ConsumerManager`
- `LabeledProducer`
- `LabeledConsumer`
- `StartupRecovery`

### External Components

- MongoDB
- RabbitMQ
- Gmail SMTP

### Frontend

- `index.html`
- `producer.html`
- `consumer.html`

# Testing Scenarios Planned

## Positive Scenarios

- [ ] Verify Producer registration succeeds with valid name, email, alphanumeric label and positive `runForMinutes`.
- [ ] Verify Consumer registration succeeds with valid name, email, alphanumeric label and positive quantity.
- [ ] Verify OTP email is sent after successful registration.
- [ ] Verify correct OTP activates the Producer.
- [ ] Verify correct OTP activates the Consumer.
- [ ] Verify verified Producer begins publishing labeled messages.
- [ ] Verify verified Consumer consumes matching labeled messages.
- [ ] Verify Producer automatically stops after `runForMinutes` expires.
- [ ] Verify Consumer automatically stops after required quantity is reached.
- [ ] Verify Producer count API returns the correct active count.
- [ ] Verify Consumer count API returns the correct active count.
- [ ] Verify delete OTP is sent for an existing Producer.
- [ ] Verify correct delete OTP successfully deletes the Producer.
- [ ] Verify Producer messaging activity stops after deletion.
- [ ] Verify non-expired Producer resumes after application restart.
- [ ] Verify Producer resumes only for its remaining duration.
- [ ] Verify Consumer resumes from previously stored `quantityConsumed`.
- [ ] Verify frontend Home page navigates correctly.
- [ ] Verify registration form transitions to OTP screen after successful registration.
- [ ] Verify Producer deletion transitions to OTP screen after valid email.
- [ ] Verify MongoDB contains the expected Producer and Consumer state.
- [ ] Verify RabbitMQ queues are created correctly.
- [ ] Verify multiple Producers can operate using the same label.

## Negative Scenarios

- [ ] Verify registration is rejected when required fields are empty.
- [ ] Verify invalid email format is rejected.
- [ ] Verify labels containing special characters are rejected.
- [ ] Verify zero Producer duration is rejected.
- [ ] Verify negative Producer duration is rejected.
- [ ] Verify zero Consumer quantity is rejected.
- [ ] Verify negative Consumer quantity is rejected.
- [ ] Verify duplicate Producer name is rejected.
- [ ] Verify duplicate Consumer name is rejected.
- [ ] Verify duplicate email is rejected.
- [ ] Verify incorrect OTP is rejected.
- [ ] Verify expired OTP is rejected.
- [ ] Verify Producer cannot become active without OTP verification.
- [ ] Verify Consumer cannot become active without OTP verification.
- [ ] Verify incorrect delete OTP cannot delete a Producer.
- [ ] Verify expired delete OTP cannot delete a Producer.
- [ ] Verify deletion of a non-existent Producer is rejected.
- [ ] Verify Producer does not become active when RabbitMQ is unavailable.
- [ ] Verify expired Producer does not restart after application restart.
- [ ] Verify completed Consumer does not restart after application restart.

## Error & Exception Handling

### Validation Errors

- [ ] Verify empty fields return appropriate validation errors.
- [ ] Verify invalid email returns an appropriate validation error.
- [ ] Verify invalid label returns an appropriate validation error.
- [ ] Verify zero or negative duration is rejected.
- [ ] Verify zero or negative quantity is rejected.
- [ ] Verify invalid data types are rejected.
- [ ] Verify malformed request data is handled safely.
- [ ] Verify missing required request fields are handled correctly.

### Business Rule Errors

- [ ] Verify duplicate name returns an appropriate error.
- [ ] Verify duplicate email returns an appropriate error.
- [ ] Verify invalid OTP returns an appropriate error.
- [ ] Verify expired OTP returns an appropriate error.
- [ ] Verify deletion of a non-existent Producer returns an appropriate error.
- [ ] Verify Producer cannot be activated without OTP verification.

### MongoDB Error Handling

- [ ] Verify appropriate handling when MongoDB is unavailable.
- [ ] Verify database failures do not crash the application.
- [ ] Verify failed database operations do not corrupt application state.
- [ ] Verify database credentials are not exposed in error responses.

### RabbitMQ Error Handling

- [ ] Verify appropriate handling when RabbitMQ is unavailable.
- [ ] Verify Producer is not marked active when RabbitMQ connection fails.
- [ ] Verify RabbitMQ failures are logged correctly.
- [ ] Verify Consumer handles RabbitMQ connection failures appropriately.

### SMTP Error Handling

- [ ] Verify appropriate handling when email delivery fails.
- [ ] Verify failed OTP delivery does not report false success.
- [ ] Verify SMTP failures are logged correctly.
- [ ] Verify SMTP credentials are not exposed.

### API Error Handling

- [ ] Verify invalid requests return an appropriate `4xx` response.
- [ ] Verify duplicate resources return an appropriate error response.
- [ ] Verify unavailable dependencies return an appropriate `5xx` response.
- [ ] Verify stack traces are not exposed to users.
- [ ] Verify internal implementation details are not exposed.
- [ ] Verify unexpected exceptions do not crash the application.
- [ ] Verify frontend displays user-friendly error messages.

## Business Use cases

### Producer Data Generation

A user wants to generate labeled data for a fixed amount of time.

**Expected flow:**

`Register → Verify OTP → Start Producer → Publish Messages → Duration Expires → Producer Stops`

### Consumer Data Consumption

A user wants to consume a fixed quantity of labeled data.

**Expected flow:**

`Register → Verify OTP → Start Consumer → Consume Messages → Required Quantity Reached → Consumer Stops`

### Active Monitoring

An operator wants to know the number of currently active Producers and Consumers.

**Expected flow:**

`GET /producer/counts`

`GET /consumer/counts`

### Secure Producer Deletion

A user wants to delete their Producer securely.

**Expected flow:**

`Enter Email → Delete OTP → Verify OTP → Delete Producer → Stop RabbitMQ Activity`

## Risks

| Risk | Impact | Description |
|---|---|---|
| Gmail SMTP unavailable | High | OTP delivery may fail or be delayed. |
| RabbitMQ unavailable | High | Messaging operations may fail. |
| MongoDB unavailable | High | Registration and state persistence may fail. |
| Timezone mismatch | Medium | OTP and Producer expiration calculations may be incorrect. |
| Application restart | Medium | Incorrect recovery may cause work to be lost or incorrectly resumed. |
| Unexpected exceptions | Medium | Lack of centralized exception handling may result in generic server errors. |
| High message volume | Medium | High-frequency publishing may increase CPU, memory and RabbitMQ usage. |

### Unit Testing

**Owner:** Development Team

**Frequency:** During development and whenever existing functionality is modified.

- [ ] Test OTP generation.
- [ ] Test OTP expiration.
- [ ] Test `OtpService.isOtpValid(...)`.
- [ ] Test `isValidLabel(...)`.
- [ ] Test `isValidEmail(...)`.
- [ ] Test duplicate name validation.
- [ ] Test duplicate email validation.
- [ ] Test Producer registration logic.
- [ ] Test Consumer registration logic.
- [ ] Test Producer expiration logic.
- [ ] Test Consumer quantity completion logic.
- [ ] Test Producer deletion logic.

### Functional testing

**Owner:** QA Team

**Frequency:** For each completed feature or functional change.

- [ ] Producer registration.
- [ ] Consumer registration.
- [ ] OTP verification.
- [ ] Producer execution.
- [ ] Consumer execution.
- [ ] Producer expiration.
- [ ] Consumer completion.
- [ ] Producer deletion.
- [ ] Active count APIs.
- [ ] Frontend registration.
- [ ] Frontend OTP flow.
- [ ] Frontend error handling.

### Integration testing

**Owner:** QA Team

**Frequency:** For each API, messaging or database integration change.

- [ ] Spring Boot ↔ MongoDB.
- [ ] Spring Boot ↔ RabbitMQ.
- [ ] Spring Boot ↔ Gmail SMTP.
- [ ] Producer ↔ RabbitMQ.
- [ ] Consumer ↔ RabbitMQ.
- [ ] MongoDB persistence.
- [ ] End-to-end registration flow.
- [ ] End-to-end messaging flow.
- [ ] Application restart recovery.

### Performance testing

Not yet executed. Planned coverage for a future test cycle:

- [ ] Measure message throughput with multiple Producers publishing to the same label concurrently.
- [ ] Measure MongoDB query performance for count and status-lookup APIs under a large number of registered Producers/Consumers.
- [ ] Measure application startup/recovery time when a large number of active Producers/Consumers exist at restart.

### Security testing

Not yet executed. Planned coverage for a future test cycle:

- [ ] Verify Producer deletion cannot succeed without a valid, correctly matched OTP.
- [ ] Verify OTP values cannot be guessed or brute-forced within their validity window.
- [ ] Verify unique constraints on `name` and `email` hold under concurrent duplicate registration attempts (race condition check).
- [ ] Verify no sensitive data (SMTP credentials, database connection strings) is exposed in API error responses or logs.
- [ ] Verify API endpoints' current lack of authentication is documented as a known gap, not silently assumed safe.

## Testrail links

Testrail run ID: N/A

## Sustainable test automation

N/A

## Smoke testing of feature

N/A

## Test Evidence

### Swagger API Endpoints

Producer and Consumer APIs exposed through Swagger for registration, OTP verification, count and unregister operations.

![Swagger API Endpoints]

<img width="1823" height="731" alt="image" src="https://github.com/user-attachments/assets/2db94534-e99f-4729-8127-1e1fcb3319a3" />

### Producer Registration

Valid Producer registration successfully creates the registration and sends an OTP.

![Producer Registration Success]

<img width="1751" height="451" alt="image" src="https://github.com/user-attachments/assets/2447c047-ac73-4b8c-83c0-fedd799eaa4a" />

### Producer OTP Verification

Successful OTP verification activates the Producer.

![Producer OTP Verification]

<img width="1775" height="399" alt="image" src="https://github.com/user-attachments/assets/3d39b351-da9d-4bb7-84e4-3ca215f983fc" />

### Producer–Consumer Message Flow

Producer publishes labeled messages and Consumer successfully consumes the corresponding messages through RabbitMQ.

![Producer Consumer Message Flow]

<img width="1532" height="416" alt="image" src="https://github.com/user-attachments/assets/115cf85f-931b-46de-a56a-1e5a28512ad0" />


### RabbitMQ Message Activity

RabbitMQ queue activity and message rates observed during Producer–Consumer execution.

![RabbitMQ Message Activity]

<img width="507" height="454" alt="image" src="https://github.com/user-attachments/assets/d04f085f-fc51-4b16-87c9-0ca6a20467ff" />

### Consumer Completion State

MongoDB confirms that the Consumer consumed the required quantity and was marked inactive.

![Consumer Completion State]

<img width="624" height="214" alt="image" src="https://github.com/user-attachments/assets/be22dbf6-b202-4976-8ef8-5ebbd8ec6eff" />

## Known Issues

- No automated test suite currently exists.
- Testing is currently performed manually using Swagger, Postman and the frontend.
- No centralized exception handling is currently implemented.
- Unexpected exceptions may result in generic `500 Internal Server Error` responses.
- API endpoints currently do not have authentication/authorization.
- OTP delivery depends on Gmail SMTP availability.
- RabbitMQ and MongoDB are hard dependencies for the application.