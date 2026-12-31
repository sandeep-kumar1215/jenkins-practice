# Jenkins practice

My practice pipelines, from a first "hello" to building a full application. Every pipeline is a declarative Jenkinsfile, and most run their steps inside Docker containers.

| Folder | What I practised |
|---|---|
| [`myfirstpipeline`](myfirstpipeline) | One stage inside a Node container |
| [`multi-stage`](multi-stage) | A different container for each stage: Maven for the back end, Node for the front end |
| [`jenkins-applicaton`](jenkins-applicaton) | Building a Spring Boot back end and a React front end in one pipeline |
| [`python-jenkins-argocd-k8s`](python-jenkins-argocd-k8s) | A delivery flow: Jenkins builds and pushes a Docker image, updates the Kubernetes files, and Argo CD deploys them |

## Run a pipeline

1. Start Jenkins with the **Docker Pipeline** plugin, on a machine where Jenkins can use Docker.
2. Make a new **Pipeline** job and choose **Pipeline script from SCM**.
3. Enter this repository's address, and the path of the Jenkinsfile you want, for example `multi-stage/jenkinsfile`.

## Credits

`python-jenkins-argocd-k8s` is not my own app. It follows [iam-veeramalla/cicd-end-to-end](https://github.com/iam-veeramalla/cicd-end-to-end), which uses the Django to-do app by [shreys7](https://github.com/shreys7/django-todo). Its Jenkinsfile still points to that project's images and repositories.
