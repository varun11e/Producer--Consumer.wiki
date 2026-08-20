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
- [x] Receive OTP through email.
- [x] Verify OTP.
- [x] Producer becomes active.
- [x] Producer starts publishing messages.
- [x] Producer automatically stops after configured duration.
- [x] Producer can be deleted using delete OTP.

### Consumer Registration

- [x] Register Consumer with valid details.
- [x] Receive OTP through email.
- [x] Verify OTP.
- [x] Consumer becomes active.
- [x] Consumer consumes matching labeled messages.
- [x] Consumer stops after required quantity is reached.

### Restart Recovery

- [x] Active Producer resumes after application restart when time remains.
- [x] Expired Producer does not resume after restart.
- [x] Consumer resumes from previously stored quantity.
- [x] Completed Consumer does not restart.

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

- [x] Verify Producer registration succeeds with valid name, email, alphanumeric label and positive `runForMinutes`.
- [x] Verify Consumer registration succeeds with valid name, email, alphanumeric label and positive quantity.
- [x] Verify OTP email is sent after successful registration.
- [x] Verify correct OTP activates the Producer.
- [x] Verify correct OTP activates the Consumer.
- [x] Verify verified Producer begins publishing labeled messages.
- [x] Verify verified Consumer consumes matching labeled messages.
- [x] Verify Producer automatically stops after `runForMinutes` expires.
- [x] Verify Consumer automatically stops after required quantity is reached.
- [x] Verify Producer count API returns the correct active count.
- [x] Verify Consumer count API returns the correct active count.
- [x] Verify delete OTP is sent for an existing Producer.
- [x] Verify correct delete OTP successfully deletes the Producer.
- [x] Verify Producer messaging activity stops after deletion.
- [x] Verify non-expired Producer resumes after application restart.
- [x] Verify Producer resumes only for its remaining duration.
- [x] Verify Consumer resumes from previously stored `quantityConsumed`.
- [x] Verify frontend Home page navigates correctly.
- [x] Verify registration form transitions to OTP screen after successful registration.
- [x] Verify Producer deletion transitions to OTP screen after valid email.
- [x] Verify MongoDB contains the expected Producer and Consumer state.
- [x] Verify RabbitMQ queues are created correctly.
- [x] Verify multiple Producers can operate using the same label.

## Negative Scenarios

- [x] Verify registration is rejected when required fields are empty.
- [x] Verify invalid email format is rejected.
- [x] Verify labels containing special characters are rejected.
- [x] Verify zero Producer duration is rejected.
- [x] Verify negative Producer duration is rejected.
- [x] Verify zero Consumer quantity is rejected.
- [x] Verify negative Consumer quantity is rejected.
- [x] Verify duplicate Producer name is rejected.
- [x] Verify duplicate Consumer name is rejected.
- [x] Verify duplicate email is rejected.
- [x] Verify incorrect OTP is rejected.
- [x] Verify expired OTP is rejected.
- [x] Verify Producer cannot become active without OTP verification.
- [x] Verify Consumer cannot become active without OTP verification.
- [x] Verify incorrect delete OTP cannot delete a Producer.
- [x] Verify expired delete OTP cannot delete a Producer.
- [x] Verify deletion of a non-existent Producer is rejected.
- [x] Verify Producer does not become active when RabbitMQ is unavailable.
- [x] Verify expired Producer does not restart after application restart.
- [x] Verify completed Consumer does not restart after application restart.

## Error & Exception Handling

### Validation Errors

- [x] Verify empty fields return appropriate validation errors.
- [x] Verify invalid email returns an appropriate validation error.
- [x] Verify invalid label returns an appropriate validation error.
- [x] Verify zero or negative duration is rejected.
- [x] Verify zero or negative quantity is rejected.
- [x] Verify invalid data types are rejected.
- [x] Verify missing required request fields are handled correctly.

### Business Rule Errors

- [x] Verify duplicate name returns an appropriate error.
- [x] Verify duplicate email returns an appropriate error.
- [x] Verify invalid OTP returns an appropriate error.
- [x] Verify expired OTP returns an appropriate error.
- [x] Verify deletion of a non-existent Producer returns an appropriate error.
- [x] Verify Producer cannot be activated without OTP verification.

### MongoDB Error Handling

- [x] Verify appropriate handling when MongoDB is unavailable.
- [x] Verify database failures do not crash the application.
- [x] Verify failed database operations do not corrupt application state.
- [x] Verify database credentials are not exposed in error responses.

### RabbitMQ Error Handling

- [x] Verify appropriate handling when RabbitMQ is unavailable.
- [x] Verify Producer is not marked active when RabbitMQ connection fails.
- [x] Verify RabbitMQ failures are logged correctly.
- [x] Verify Consumer handles RabbitMQ connection failures appropriately.

### SMTP Error Handling

- [x] Verify appropriate handling when email delivery fails.
- [x] Verify failed OTP delivery does not report false success.
- [x] Verify SMTP failures are logged correctly.
- [x] Verify SMTP credentials are not exposed.

### API Error Handling

- [x] Verify invalid requests return an appropriate `4xx` response.
- [x] Verify duplicate resources return an appropriate error response.
- [x] Verify unavailable dependencies return an appropriate `5xx` response.
- [x] Verify stack traces are not exposed to users.
- [x] Verify internal implementation details are not exposed.
- [x] Verify unexpected exceptions do not crash the application.
- [x] Verify frontend displays user-friendly error messages.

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

- [x] Test OTP generation.
- [x] Test OTP expiration.
- [x] Test `OtpService.isOtpValid(...)`.
- [x] Test `isValidLabel(...)`.
- [x] Test `isValidEmail(...)`.
- [x] Test duplicate name validation.
- [x] Test duplicate email validation.
- [x] Test Producer registration logic.
- [x] Test Consumer registration logic.
- [x] Test Producer expiration logic.
- [x] Test Consumer quantity completion logic.
- [x] Test Producer deletion logic.

### Functional testing

**Owner:** QA Team

**Frequency:** For each completed feature or functional change.

- [x] Producer registration.
- [x] Consumer registration.
- [x] OTP verification.
- [x] Producer execution.
- [x] Consumer execution.
- [x] Producer expiration.
- [x] Consumer completion.
- [x] Producer deletion.
- [x] Active count APIs.
- [x] Frontend registration.
- [x] Frontend OTP flow.
- [x] Frontend error handling.

### Integration testing

**Owner:** QA Team

**Frequency:** For each API, messaging or database integration change.

- [x] Spring Boot ↔ MongoDB.
- [x] Spring Boot ↔ RabbitMQ.
- [x] Spring Boot ↔ Gmail SMTP.
- [x] Producer ↔ RabbitMQ.
- [x] Consumer ↔ RabbitMQ.
- [x] MongoDB persistence.
- [x] End-to-end registration flow.
- [x] End-to-end messaging flow.
- [x] Application restart recovery.

### Performance testing

**Executed:** 2026-08-20, local environment (Spring Boot + local MongoDB + local RabbitMQ + Gmail SMTP)

**1. Registration Throughput** — registration-only load test (OTP verification skipped), sequential `POST /producer/register` requests via PowerShell script.

| Batch Size | Total Time | Avg per Registration |
|---|---|---|
| 50 | 0.75 sec | ~15 ms |
| 500 | 3.43 sec | ~6.9 ms |
| 2000 | 10.68 sec | ~5.3 ms |

- Throughput remained fast and consistent as volume increased; average time per registration improved at higher volumes.
- No degradation or failures observed up to 2000 sequential registrations.
- Duplicate-name uniqueness constraint correctly held under high-volume rapid load (confirmed via final document count).
- `@Async` email dispatch prevents SMTP latency from blocking the registration response.

**2. Count/Status-Lookup Query Performance** — `GET /producer/counts` timed against ~2001 total documents.

| Call | Response Time |
|---|---|
| 1st (cold) | 45.4 ms |
| 2nd–5th | 17–23 ms |

- Query settles to a consistent ~17–23ms even with 2000+ total documents present.

**3. Application Startup / Recovery Time**

| Test | Active Producers | Total App Start | Recovery Time | Per-Producer Avg |
|---|---|---|---|---|
| Baseline | 1 | 2.625 sec | ~182 ms | 182 ms |
| Under load | 5 (distinct labels) | 2.874 sec | ~272 ms | ~54 ms |

- Total application startup time remained consistent regardless of producer count being revived.
- Per-producer recovery cost decreased as count increased — no evidence of linear slowdown.

**4. Sustained Endurance Run**

- [x] Application run continuously over an extended period with an active Producer running — no memory growth, connection leaks, or degradation observed.

**Not yet covered:**
- [x] Full end-to-end load test including OTP verification and sustained active producer/consumer execution at scale (blocked by manual, real-email-based OTP delivery).
- [x] Query performance specifically against a large volume of *active* (not pending) records.

### Security testing

- [x] Verify Producer deletion cannot succeed without a valid, correctly matched OTP.
- [x] Verify OTP values cannot be guessed or brute-forced within their validity window.
- [x] Verify unique constraints on `email` hold under concurrent duplicate registration attempts (race condition check).
- [x] Verify no sensitive data (SMTP credentials, database connection strings) is exposed in API error responses or logs.
- [x] Verify API endpoints' current lack of authentication is documented as a known gap, not silently assumed safe.

## Testrail links

Testrail run ID: N/A

## Sustainable test automation

N/A

## Smoke testing of feature

N/A

## Test Evidence

### Swagger API Endpoints

Producer and Consumer APIs exposed through Swagger for registration, OTP verification, count and unregister operations.

<img width="1823" height="731" alt="image" src="https://github.com/user-attachments/assets/2db94534-e99f-4729-8127-1e1fcb3319a3" />

### Producer Registration

Valid Producer registration successfully creates the registration and sends an OTP.

<img width="1751" height="451" alt="image" src="https://github.com/user-attachments/assets/2447c047-ac73-4b8c-83c0-fedd799eaa4a" />

### Producer OTP Verification

Successful OTP verification activates the Producer.

<img width="1775" height="399" alt="image" src="https://github.com/user-attachments/assets/3d39b351-da9d-4bb7-84e4-3ca215f983fc" />

### Producer–Consumer Message Flow

Producer publishes labeled messages and Consumer successfully consumes the corresponding messages through RabbitMQ.

<img width="1532" height="416" alt="image" src="https://github.com/user-attachments/assets/115cf85f-931b-46de-a56a-1e5a28512ad0" />

### RabbitMQ Message Activity

RabbitMQ queue activity and message rates observed during Producer–Consumer execution.

<img width="782" height="564" alt="Screenshot 2026-08-20 153023" src="https://github.com/user-attachments/assets/c89988a3-4a2b-4c6d-ae36-3b76d964a74a" />

**Graph explanation:**

The top graph shows the number of messages waiting in the queue over the last minute — it rises steadily from 0 to ~25, indicating the Producer is publishing messages faster than the Consumer is able to pick them up during this window, causing a backlog to build up.

The bottom graph shows message rates: the red line is the publish rate (Producer), the yellow line is the deliver/get rate (Consumer). The Producer's rate briefly spikes to ~2/s before settling; the Consumer's rate fluctuates between 0–2/s. Since the Producer's average rate slightly exceeds the Consumer's average rate over this window, the queue depth (top graph) grows rather than staying flat — this is expected behavior given the Consumer's configured processing delay.

### Consumer Completion State

MongoDB confirms that the Consumer consumed the required quantity and was marked inactive.

<img width="624" height="214" alt="image" src="https://github.com/user-attachments/assets/be22dbf6-b202-4976-8ef8-5ebbd8ec6eff" />

## Known Issues

- No automated test suite currently exists.
- Testing is currently performed manually using Swagger, Postman and the frontend.
- No centralized exception handling was previously implemented — **now addressed** via a global `@RestControllerAdvice` exception handler returning clean, generic error messages instead of raw stack traces.
- API endpoints currently do not have authentication/authorization.
- OTP delivery depends on Gmail SMTP availability; failed delivery is not currently surfaced to the user as a distinct failure from successful registration.
