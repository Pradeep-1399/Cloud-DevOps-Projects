# End-to-End Webpage Deployment Using Jenkins, GitHub & Ansible

## Project overview

Implemented an automated webpage deployment workflow integrating GitHub, Jenkins, Groovy pipeline scripting, and Ansible.

## Workflow

1. Maintain webpage source code in GitHub.
2. Configure Jenkins to check out the repository.
3. Define pipeline stages using a Groovy-based Jenkinsfile.
4. Run Ansible tasks to configure the target Linux web server and deploy the webpage.
5. Review Jenkins console output and verify the deployed webpage.

See the [deployment workflow diagram](./diagrams/deployment-workflow.md).

## Repository evidence and reference files

- [Jenkins pipeline example](./Jenkinsfile.example)
- [Ansible inventory template](./ansible/inventory.ini.example)
- [Ansible deployment playbook](./ansible/deploy-web.yml)
- [Sample webpage](./ansible/index.html)

> **Important:** The files in this folder are reference examples prepared to document the project. Replace the sample host, SSH user, Jenkins agent configuration, credentials, and environment-specific values before running them. These are not screenshots or captured logs from your original environment.

## Outcome

Demonstrates GitHub source integration, Jenkins pipeline automation, Groovy scripting, Ansible configuration management, and automated webpage deployment.
