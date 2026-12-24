# DevOps Demos

This collection pairs tool setup guides with four deployment labs. Follow a Java web archive (WAR) from a Jenkins build to a Tomcat server, then see how the deployment changes when Docker and Ansible enter the process.

## Tool guides

Start with [Jenkins](Jenkins/) and [Tomcat](Tomcat/). The [Ansible guides](Ansible/) include dynamic inventory and RHEL 8 setup. Additional notes cover [S3 artifacts](Jenkins/S3_Artifact_for_Jenkins.md), [Kubernetes setup](Kubernetes/k8s-setup.md) and [SonarQube](SonarQube/).

## Lab sequence

| Lab | What you practise |
| --- | --- |
| [1. Jenkins and Tomcat](SimpeDevOpsProjects/Project-01.MD) | Build from Git, deploy a WAR and configure Jenkins to poll for changes. |
| [2. Ansible](SimpeDevOpsProjects/Project-02.MD) | Transfer the build over SSH and use a playbook to deploy to Tomcat. |
| [3. Docker on EC2](SimpeDevOpsProjects/Project-3.MD) | Prepare a Docker host, build an image and check the running application in a browser. |
| [4. Docker Hub and Ansible](SimpeDevOpsProjects/Project-4.MD) | Publish an image and use Ansible to run it on the target host. |

These are manual walkthroughs. Review the sample repository URLs, host addresses, credentials and tool versions before using them in a lab.
