## Notes from the meeting

Whiteboard's snapshot:

![IMG_2173](https://github.com/AutomatedProcessImprovement/process-improvement-explorer/assets/6259054/e25c0aa0-6986-48af-80d0-745f4c4252a4)

List of **utility services**:

- Project Management: groups assets (files) and their users into more manageable components (projects)
- Store
- Users Management
- Auth (authorisation + authentication)

List of **core services** from the process mining domain:

- Discoverer
- Simulator
- Optimizer

**PIX main application** high-level components:

- UI app: one UI app for all the services
- Back-end: serves the UI app
- [optional] A common library of React UI components

## Unresolved questions

- Potentially big files might be transferred via HTTP several times unnecessarily. It would be good to avoid this (using a disk volume?)
- If we delay Users Management implementation, how we can ensure that we can integrate it later?

## Tools and technologies to consider

### Operations

- [Ansible](https://docs.ansible.com/ansible/latest/index.html) for setting up and configuring machines. As an example, Waiting Time Backend uses it for automated deployment: [deploy.yaml](https://github.com/AutomatedProcessImprovement/waiting-time-backend/blob/main/deploy.yaml), [hosts.yaml](https://github.com/AutomatedProcessImprovement/waiting-time-backend/blob/main/hosts.yaml), executed by the GitHub Actions' [deployment job](https://github.com/AutomatedProcessImprovement/waiting-time-backend/blob/main/.github/workflows/deploy.yaml)

### Development

- For Python, [Black](https://black.readthedocs.io/en/stable/) code formatter to unify our formatting throughout projects
- [gRPC](https://grpc.io)
- [OpenAPI Generator](https://openapi-generator.tech)