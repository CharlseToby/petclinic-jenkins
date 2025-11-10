// This Jenkinsfile defines the full CI/CD pipeline
pipeline {
    agent any // We define agents per-stage

    environment {
        // Change to your Docker Hub username
        DOCKER_HUB_REPO = "teeceee/petclinic"
        // Credentials ID for Docker Hub
        DOCKER_CREDS_ID = "docker-hub-creds"
        // Credentials ID for SonarQube
        SONAR_TOKEN_ID = "sonar-token"
        // Assumes SonarQube is running at this service name
        SONAR_HOST_URL = "http://sonarqube.sonarqube.svc.cluster.local:9000"
    }

    stages {
        stage('Checkout') {
            steps {
                // Checkout code from the SCM (GitHub)
                checkout scm
            }
        }

        stage('Run Tests') {
            agent {
                // Use a Maven container to run tests
                docker { image 'maven:3.8-openjdk-17' }
            }
            steps {
                echo 'Running Maven tests...'
                sh 'mvn clean test'
            }
        }

        stage('SonarQube Analysis') {
            // This stage assumes you have deployed SonarQube to your cluster
            agent {
                docker { image 'maven:3.8-openjdk-17' }
            }
            steps {
                withCredentials([string(credentialsId: SONAR_TOKEN_ID, variable: 'SONAR_TOKEN')]) {
                    sh """
                    mvn verify sonar:sonar \
                      -Dsonar.projectKey=petclinic \
                      -Dsonar.host.url=${SONAR_HOST_URL} \
                      -Dsonar.login=${SONAR_TOKEN}
                    """
                }
            }
        }

        stage('Build & Push Image') {
            agent {
                // Use a Kaniko container for a secure, daemon-less build
                kubernetes {
                    yaml """
                    apiVersion: v1
                    kind: Pod
                    spec:
                      containers:
                      - name: kaniko
                        image: gcr.io/kaniko-project/executor:v1.14.0
                        imagePullPolicy: Always
                        command: ["/bin/sh", "-c"]
                        args: ["cat > /dev/null"]
                        volumeMounts:
                          - name: docker-config
                            mountPath: /kaniko/.docker
                      volumes:
                        - name: docker-config
                          configMap:
                            name: docker-config
                    """
                }
            }
            steps {
                container('kaniko') {
                    // Create a Docker config.json for Kaniko to authenticate
                    withCredentials([usernamePassword(credentialsId: DOCKER_CREDS_ID, passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                        sh 'echo "{\\"auths\\":{\\"https://index.docker.io/v1/\\":{\\"auth\\":\\"$(echo -n ${USER}:${PASS} | base64)\\"}}}" > /kaniko/.docker/config.json'
                    }

                    // Run the Kaniko build
                    // It builds 'Dockerfile' from the context and pushes to the repo
                    sh """
                    /kaniko/executor --context ${env.WORKSPACE} \
                                     --dockerfile ${env.WORKSPACE}/Dockerfile \
                                     --destination ${DOCKER_HUB_REPO}:b${env.BUILD_NUMBER}
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            agent {
                // Use a container that has kubectl available
                docker { image 'docker.io/bitnami/kubectl:1.30' }
            }
            steps {
                // Use the Kubernetes plugin to securely connect
                // to the cluster using the Jenkins ServiceAccount
                kubernetesDeploy(
                    kubeconfigId: "", // Empty means use in-cluster auth
                    configs: "petclinic-deployment.yaml, petclinic-service.yaml"
                )
                
                // Wait for the rolling update to complete
                sh 'kubectl rollout status deployment/petclinic-deployment'
            }
        }
    }

    post {
        always {
            // Clean up the workspace after the build
            cleanWs()
        }
    }
}