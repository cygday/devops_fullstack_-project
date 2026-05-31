pipeline {

    agent any

    environment {

        IMAGE_NAME = "cygday/flask-fullstack-devops:v2"
        IMAGE_TAG = "cygday/flask-fullstack-devops:v2"
	SSH_CREDS = credentials('target-server-ssh-key')

    }

    stages {

        stage('Checkout') {

            steps {
                checkout scm
            }

        }

        stage('Build Docker Image') {

            steps {

                sh """
		docker --version \
                docker build \
                -t ${IMAGE_NAME}:${IMAGE_TAG} .
                """
            }

        }

        stage('Docker Login') {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'cygday',
                        passwordVariable: 'cygday1@_A'
                    )
                ]) {

                    sh '''
                    echo $DOCKER_PASS | docker login \
                    -u $DOCKER_USER \
                    --password-stdin
                    '''
                }
            }
        }

        stage('Push Image') {

            steps {

                sh """
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                """
            }

        }

        stage('Deploy with Ansible') {

            steps {

                sh """
                ansible-playbook \
                -i ansible/inventory \
                ansible/deploy.yml \
                --extra-vars "image=${IMAGE_NAME}:${IMAGE_TAG}"
                """
            }

        }

        stage('Verify Deployment') {

            steps {

                sh """
                kubectl get pods
                kubectl get svc
                """
            }

        }

    }

    post {

        success {
            echo 'Deployment Successful'
        }

        failure {
            echo 'Deployment Failed'
        }

    }

}
