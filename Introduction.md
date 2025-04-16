This documentation provides a practical overview of Mock OPIN and how to use it — whether through the Conformance Suite, locally, or via direct API testing using tools like Postman.

## What is Mock OPIN
Mock OPIN (Open Insurance) is the model data provider of the Open Insurance ecosystem — it is an open-source application that simulates a participant and its users. Its purpose is to offer a standardized, reference implementation that supports ecosystem participants in:

* Accelerating the development of compliant applications;
* Understanding test behaviors in the Conformance Suite;
* Eliminating technical barriers through a reusable and accessible tool.

By providing a fully open-source and preconfigured solution, Mock OPIN can be integrated into internal pipelines to support testing and development efforts, strengthening quality assurance across the ecosystem.

## Where to Find Mock OPIN
Mock OPIN is available as an open-source project and is also deployed for general use. The Mock OPIN server is properly registered in the Sandbox Directory, along with essential testing information such as its well-known endpoint and resource URLs.

## Obtaining the Mock OPIN URIs
The Mock OPIN is registered under the OPEN INSURANCE BRASIL - PEERS organization, which has the following identifiers:

```
"OrganisationId": "4b75db2e-a0c0-4359-a077-684e88fa695c",
"OrganisationName": "OPEN INSURANCE BRASIL - PEERS",
```
You can search for it in the Sandbox Directory using either the `CustomerFriendlyName` or the `AuthorisationServerId`:

```
"CustomerFriendlyName": "Mock Insurance - sandbox",
"AuthorisationServerId": "2597c75c-01d4-414e-84ba-e61384c67382"
```
![image](https://github.com/user-attachments/assets/06e9a4fa-e88f-45a5-8400-0ef97ca4886d)

Within the Authorisation Server, it is possible to obtain the well-known endpoint, registered as the "OpenID Discovery Document URI" and all of the resources that the Mock OPIN currently supports, as shown below:
![image](https://github.com/user-attachments/assets/5d9d0a9e-0c6f-479e-a401-d8524c45d2df)


## Contact and Support
If you encounter any issue or have questions, please open an issue at: https://gitlab.com/raidiam-conformance/open-insurance/open-insurance-brasil/-/issues

## Issues and Questions
In case you find any issues or have any questions regarding the usage of the Mock OPIN please raise a ticket directly on the following GitLab page: https://gitlab.com/raidiam-conformance/open-insurance/open-insurance-brasil/-/issues.