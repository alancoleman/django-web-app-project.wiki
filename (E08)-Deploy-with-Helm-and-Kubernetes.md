## Hackershack
* How to make a website with Python and Django - DEPLOY AN APPLICATION WITH HELM AND KUBERNETES (E08)
* https://www.youtube.com/watch?v=CELsEhInIEc&t=1413s

## Install software

### Kubernetes

* Enable Kubernetes in Docker desktop settings 
* Install kubectl, a command line tool used to inspect pods that are running in a Kunernetes cluster https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management

### Helm
* Install Helm, for templating Kubernetes resource configuration  https://helm.sh/docs/intro/install/

## Create Kubernetes resource definitions
### Helm
1. `mkdir helm` and `cd helm`
2. Create a Helm chart, which is a collection of Kubernetes resources: `helm create django-website`

### chart.yaml

The main configuration for your chart

### values.yaml

Contains values for your configuration that can be changed depending on where you want to deploy the application.

### Templates directory

Contains various yaml files
* `deployment.yaml` - a configuration on how you want to deploy your application, the number or replicas of pods etc
* `hpa.yaml` - Horizontal Pod Autoscaling. Set to false by default in values.yaml
* `ingress.yaml` - Sets DNS Routing rules, a hostname can be defined here
* `service.yaml` - Defines a Kubernetes service name that can be hit in the cluster. If several different services are running in the cluster they can be referenced by this service name
* `serviceaccount.yaml` - Gives pods permissions to act within the cluster

## Create a Kubernetes pod

### Create pod

1. Open `helm/django-website/values.yaml`
2. Observe the `image:repsoitory` name, this is the Docker image that has been specified for the service about to be created. As it stands this Helm chart will deploy with an `nginx` image
3. Navigate to the root of the project in the terminal if not already there
4. Run `helm upgrade --install  django-tutorial ./helm/django-website` --install will install if the chart is not available. django-tutorial will be the name prefix for all of the resources created
5. Run `kubectl get pod` to see the pod, which may or may not be running straight away

### Port pod forward

Map the local port to the port running on the pod.

1. Run `kubectl port-forward django-tutorial-django-website-5b8d88fc9f-5pch2 8080:80`
2. Navigate to http://localhost:8080/ in a browser to see the nginx server working

In the above command the local port 8080 is mapped to the port running on the pod. The pod container port can be located in `helm/django-website/templates/deployment.yaml`. The value may be referenced to `helm/django-website/values.yaml` 

3. Kill the port forward with CTRL + C

## Prepare Docker Hub

1. Create an account on Docker Hub if one hasn't been created already
2. Create a private repo in Docker Hub, in this example it's called: `acolemandocker/hackershack-website-tutorial`
3. Login locally to Docker hub. Can be a bit fiddly on Linux. Here is the official documentation: https://docs.docker.com/desktop/get-started/

### Docker login

Various OS may differ.

1. Run `docker login` to login through the terminal using a username and password pair
2. Run `sudo docker login` to login through browser authentication

### Tag and upload Docker image to a Docker Hub repo

The Docker image is going to be pushed to Docker Hub, this will make it a whole lot easier when to poll the image into the Kubernetes cluster. Whilst it is possible to reference Docker images from a local machine, referencing from Hub is more appropriate for production.

1. Run `docker images` to inspect images, observe `hackershack-website-tutorial`
2. Tag the latest image with a version. run `docker tag hackershack-website-tutorial:latest acolemandocker/hackershack-website-tutorial:v0.0.3` Note the version name and remote repo used in the name
3. Run `docker images` to inspect images, observe the new repo with new tag `acolemandocker/hackershack-website-tutorial`
4. Push the new Docker image to Docker Hub by running `docker push acolemandocker/hackershack-website-tutorial:v0.0.`
5. Observe the repo in Docker Hub

## Deploy

### Remove the Helm release created earlier

This will remove all resources created for that release and prevent any conflicts
1. Run `helm delete django-tutorial`
2. Observe the Kubenetes pod removal by running `kubectl get pod`

### Create a Docker Hub credentials secret


1. Run `kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v2/ --docker-username=USERNAME --docker-password=PASSWORD --docker-email=EMAIL`
2. Run `kubectl get secret` to observe the secret

### Update deployment to use secret in order to authenticate with Docker

1. Open `django-website/helm/django-website/templates/deployment.yaml`
2. Locate the `imagePullSecrets:` templated value
3. Open  `django-website/helm/django-website/values.yaml`
4. Locate `imagePullSecrets: []`
5. Add a new value in the array `imagePullSecrets: ["regcred"]`

### Update deployment to use the image pushed to the Docker Hub repo

1. Open `django-website/helm/django-website/templates/deployment.yaml`
2. Locate `image:` and upadate with the Docker Hub repo pushed earlier
3. Update `image:tag`

### Ensure that the deployment is starting the service properly

1. Open `django-website/Makefile`
2. Update tags at the top of the file with relevant variables
3. Add `start-server` command to be referenced in the Helm `deployment.yaml` file
4. Open `django-website/helm/django-website/templates/deployment.yaml`
5. Update `template:spec:containers:command` with `make` and the `start-server` command

### A dry run before deployment

A dry run will attempt to push the Helm release into the Kubernetes cluster, but will stop short of actually doing it. A dry run outputs the generated yaml files.

1. Run `helm upgrade --install --dry-run --debug django-tutorial ./helm/django-website`
2. Observe the output in the terminal. Note the `imagePullSecrets:` and `containers:command` that was added above

### Rebuild the Docker image and push to Hub

The makefile that has been updated with the start-server command isn't in the Docker image, it requires rebuilding.

1. Run make `build-dev` or whatever command is required
2. Run make `push tag=v0.0.4` Login maybe required
3. Observe the new tagged image in Docker Hub

### Update the Kubernetes pod to use the new Docker image

1. Open `django-website/helm/django-website/values.yaml` 
2. Update `image:tag` with the new tag name
3. Open `django-website/helm/django-website/Chart.yaml`
4. Increment the `version` so Helm can update the chart correctly
5. Run `helm upgrade --install django-tutorial ./helm/django-website`
6. Observe the new pod by running `kubectl get pods`

Note: If building the production image, ensure that the `Makefile` is copied in `Dockerfile`. It will be automatically copied with everything in the dev build, however production explicitly determines what is copied.

## Database

### Add a subchart for PostgreSQL to Helm

1. Update `dependencies`. 
2. Observe the Helm repository list by running `helm repo list`
3. Start by adding the Bitnami chart repository `helm repo add bitnami https://charts.bitnami.com/bitnami`
4. Observe the new Helm repository list by running `helm repo list`
5. Observe the Bitnami charts by running `helm search repo bitnami`
6. Open `django-website/helm/django-website/Chart.yaml`
7. Add a dependency to chart.yaml, the following example uses PostgreSQL. The version setting is the version of the chart, not the PostgreSQL Version.
8. The `dependencies:repository` @ setting is a reference to the local repo that was installed above. If there is no local Bitnami helm chart repo then a URL can be used to access the chart directly
8. Run `helm dep up` to update the Helm dependencies in the project
9. Observe the new .tgz directory that has been added to the `django-website/helm/django-website/charts` directory. No need to upack this .tgz file

Additional documentation:

* https://www.alancoleman.co.uk/blog/2024/09/12/using-bitnami-helm-charts/
* https://github.com/bitnami/charts/tree/main/bitnami/postgresql

### Enable PostgreSQL

1. Open `django-website/helm/django-website/values.yaml`
2. Update with PostgreSQL settings
3. Open `django-website/helm/django-website/templates/_helpers.tpl`
4. Define the `django-website.db.env`
5. Note that the host is the release name flag from the Makefile helm-deply command, appended with `-postgresql`
6. Note the values that are stored in `django-website/helm/django-website/values.yaml`
7. The values that can be set for this environment are available in the Bitnami charts GitHub page. https://github.com/bitnami/charts/tree/main/bitnami/postgresql
8. Some of the values noted above have defaults, however declaring them makes them a little more obvious
9. Note that the name of the password key is the same as the service

### Inject environment variables into the deployment

1. Open `django-website/helm/django-website/templates/deployment.yaml`
2. Add `env:` to `containers:` and reference the environment definition added to `_helpers.tpl`

### Dry run

1. Move back to the main directory in the terminal
2. Run `helm upgrade --install --dry-run --debug django-tutorial ./helm/django-website`













