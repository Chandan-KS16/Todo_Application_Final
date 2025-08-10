pipeline {
    agent any

    parameters {
        booleanParam(
            name: "DESTROY_RESOURCES",
            defaultValue: false,
            description: "Check this to destroy the infrastructure after deployment"
        )
    }

    environment {
        DOCKER_IMAGE = "chandan6/todo_app_final:latest"
        AWS_REGION = "ap-south-1"
        CLUSTER_NAME = "todo-cluster"
    }

    stages {

        stage("Checkout Code") {
            steps {
                git credentialsId: 'git-cred', url: 'https://github.com/Chandan-KS16/Todo_Application_Final.git'
            }
        }

        stage("Install Dependencies") {
            steps {
                dir("frontend") {
                    sh "npm ci"
                }
            }
        }

        stage("Build Docker Image") {
            steps {
                sh "docker build -t $DOCKER_IMAGE ."
            }
        }

        stage("Login & Push to DockerHub") {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "dhub-cred",
                        usernameVariable: "DOCKER_USERNAME",
                        passwordVariable: "DOCKER_PASSWORD"
                    )
                ]) {
                    sh """
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                        docker push $DOCKER_IMAGE
                    """
                }
            }
        }

        stage("Deploy to Kubernetes") {
            steps {
                withCredentials([[
                    $class: "AmazonWebServicesCredentialsBinding",
                    credentialsId: 'aws-cred'
                ]]) {
                    sh """
                        aws eks --region $AWS_REGION update-kubeconfig --name $CLUSTER_NAME
                        kubectl apply -f k8s/deployment.yaml
                        kubectl apply -f k8s/service.yaml
                    """

                    sh """
                        echo "Waiting for external IP..."
                        for i in {1..10}; do
                            EXTERNAL_IP=\$(kubectl get svc todo-frontend-service -o=jsonpath='{.status.loadBalancer.ingress[0].hostname}')
                            if [ -n "\$EXTERNAL_IP" ]; then
                                echo "App exposed at: http://\$EXTERNAL_IP"
                                break
                            fi
                            sleep 10
                        done
                    """
                }
            }
        }

        stage("Destroy (Optional)") {
            when {
                expression { params.DESTROY_RESOURCES }
            }
            steps {
                echo "Destroy flag is ON. Running cleanup..."
                sh "./destroy.sh"
            }
        }
    }

    post {
        success {
            echo ' Deployment successful!'
        }
        failure {
            echo ' Deployment failed.'
        }
        always {
            cleanWs()
        }
    }
}
