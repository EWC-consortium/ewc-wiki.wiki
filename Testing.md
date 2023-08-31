

# Introduction 

This information is provided at the beginning of testing in EWC. We will adapt and extend it as we go along. This means that not all areas are covered yet, mostly because we haven’t had the time yet, but also because we want to test the early set up and be flexible about changing it as we go along. 

In EWC there will be a lot of testing and piloting. We will be testing technology, compliance to standards and interoperability, functionality and safety. This will be done across the ecosystem – against platforms, validators/simulators but mainly against each-other.

We will actively test most of the roles in the ARF ecosystem.
![image](https://github.com/EWC-consortium/ewc-wiki/assets/141429170/7524c895-0c51-4e17-b627-6408671a9b22)

In the call for the LSPs and the proposal, it is mentioned that services must eventually be deployed in pre-production. 

## Types of tests in EWC
We roughly have 4 types of testing in EWC with different purposes:
1. **Connectivity-testing** 
   Can we reach each other? This test verifies that every service is reachable and is the first step in “activating” a service. It will run continuously throughout the project and involve all operational participants.
2. **Interoperability-testing**  
   Verify that our services work together with the wallet. This will test the implementation of the protocols and standards in the various services when executing the scenarios. Next to basic functionalities, testing will be based on the business scenarios from WP2 and WP3 and cover all requirements from the ARF (Type I) and additional requirements from the EWC scenarios (Type II).
3. **End-user piloting**  
   Do end-users understand what we built and how to handle our services? We will test various scenarios and transactions in 3 planned phases, based on maturity.
4. **Security and privacy assessments** 
   We need to ensure quality, compliance and protection on our services. 

# Service Catalogue and Test Catalogue
To facilitate the start of testing, we will begin with a few simple overviews of services involved. These will be elaborated and/or replaced by other tools later on in the pilot (e.g. trust anchors, trust lists, key management).

## <a id="service-catalogue"></a> EWC Service Catalogue
The [EWC Service Catalogue](https://nextcloud.ewc-consortium.eu/s/fzw6rMeSqjH9Z26) (on EWC NextCloud) provides an overview of the operational services that are capable of testing in EWC and are operational on the endpoint-response (connectivity testing). There are separate sheets for the various operational roles.

**RPs / Verifiers** – all participants in the role of Relying Party (operating a service for verifying attestations).  
**Issuers** – all participants who have a service that issues attestations (credentials, attributes) to the wallets. Note that virtually all issuing-services will use some form of authentication and therefore should support the basic verification services.  
**Signing** – all participants who will provide a signing service (either to/from the wallet or initiated by an RP). We don’t expect the signing services to be operational early on, but signing services will use some form of authentication and therefore should support the basic verification services.  
**Wallets** – all participants who provide an operational wallet.


Details to be provided in the Service Catalogue for RPs-Verifiers/Issuers/Signing:
* Service endpoint URL: the URL of the service endpoint. This service must respond to a public ping endpoint according to the specifications in connectivity testing.
* Short service description: a brief description or the name of the service, avoiding version numbers and such (those should be on the index-page of the ping-endpoint-response, or the information should be linked to from there).
* Organisation name: the name of the (participant) organisation operating this service.
* Issues Contact GitHub Account: the GitHub account of the person handling (or triaging) the issues for your service. 
* Capabilities: the date when the capabilities (standards/protocols) are supported by this service.

Additional details to be provided in the Service Catalogue for Wallets:
* Download URL or App-name and App-store: the location where a (test-)wallet instance can be retrieved.
* Endpoint URL (if applicable): the URL of a (test-)wallet endpoint. This service must respond to a public ping endpoint according to the specifications in connectivity testing.
* Short description: a brief description on the (test-)wallet at the given location/endpoint.

## EWC Test Catalogue
The [EWC Test Catalogue ](https://nextcloud.ewc-consortium.eu/s/QwD57denHWcmqLn)(on EWC NextCloud) provides an overview of all the operational interop-test-scenarios and the services that are (or can be) involved in testing them. There are different overviews per sheet:

**Test Scenarios** – All test scenarios with a short description, a link to the test scenario document, the status (Active, Closed, Design) and the linked test cases.  
**Test Cases** – All test cases, their status (Active, Closed, Design), a link to the test case template and the roles involved in the test case.  
**Test Services** – All services involved in a test scenario (and in which roles). Services can be listed multiple time (separate lines for each test scenario they engage in). 

A test scenario is a document that describes the interoperability test scenario and provides information on the rationale (what is being tested and why). It contains information on who is eligible for testing (which types of participants / which roles) and lists the test cases involved in the scenario.

A test case is a template describing the test, instructions, test-steps and pass/fail criteria. It lists all the services/participants engaged in the test case. This template is also used for reporting back on executed tests.

# Reporting And Handling Issues
EWC uses a [GitHub Project for Testing](https://github.com/orgs/EWC-consortium/projects/2). This is a private repository. If you’re added to the EWC-consortium on GitHub, you can access it. 
Every operational participant must have 1 or more persons to manage issues. These must be added to the [EWC-consortium on Github](https://github.com/EWC-consortium). This will be done when you onboard your service for testing and it is added to the [EWC Service Catalogue](#service-catalogue).
* Persons from your organisation who will be handling test-issues reported by others on your services. (List 1 person per service in the EWC Service Catalogue for this. If more are involved, that person can re-assign the issues to their colleagues.)
* Persons from your organisation who will be reporting test-issues found when testing against other services and handle any responses on these reported issues.

Before reporting any issues on interoperability tests, you must run a connectivity test to ensure the cause is not in the connectivity-domain.

Issues in GitHub can be placed in various swim-lanes (descriptions present in GitHub):
* Open issues: new issues that are reported, but not yet being worked on.
* In progress: issues that have been picked up by the assignee and are being worked on.
* Waiting for confirmation: issues that have been resolved and now re-assigned to the original reporter (or another relevant party) for confirmation of fix.
* Closed: after resolving of the issue has been confirmed, the issue is moved here.

There are various labels available to label the issues. These can be changed according to our needs.

The GitHub project provides a number of views that can be changed upon request:
* Board-view – swimlanes for status of issue
* List-view – spreadsheet-type view of all issues
* Sorted by labels – showing the number of issues per label and allow filtering per label
* Sorted by Assignees – showing the number of issue per assignee and allow filtering per assignee