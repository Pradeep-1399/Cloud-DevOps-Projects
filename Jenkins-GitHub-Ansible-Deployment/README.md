# End-to-End Webpage Deployment Using Jenkins, GitHub & Ansible

## Project overview

Implemented an automated webpage deployment workflow integrating GitHub, Jenkins, Groovy pipeline scripting, and Ansible. The workflow connects source-code management with pipeline execution and automated deployment to a Linux web server.

## Technologies

Jenkins · GitHub · Groovy · Jenkinsfile · Ansible · Linux · CI/CD

## Deployment workflow

1. Webpage source code is maintained in a GitHub repository.
2. Jenkins retrieves the source code from GitHub.
3. A Groovy-based Jenkins pipeline defines and coordinates the deployment stages.
4. Ansible executes deployment tasks on the target Linux environment.
5. The deployed webpage is made available through the configured web server.

See the [deployment workflow diagram](./diagrams/deployment-workflow.md).

## Project configuration

- [Jenkins pipeline definition](./Jenkinsfile.example)
- [Ansible inventory configuration](./ansible/inventory.ini.example)
- [Ansible webpage deployment playbook](./ansible/deploy-web.yml)
- [Sample webpage](./ansible/index.html)

The pipeline and playbook demonstrate the integration between source control, continuous integration, configuration management, and application deployment. Environment-specific values such as the target host, SSH user, and credentials are managed through configuration.

## Key implementation areas

- GitHub repository integration and source checkout
- Jenkins job and pipeline configuration
- Declarative pipeline structure and Groovy scripting
- Automated deployment tasks using Ansible
- Linux web server configuration
- Pipeline execution monitoring and deployment validation

## Project outcome

A structured CI/CD workflow that integrates GitHub, Jenkins, and Ansible to automate webpage deployment and demonstrate core DevOps automation practices.
