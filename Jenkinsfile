pipeline {
    agent any

    tools {
        maven "MAVEN"
    }

    stages {
        stage('Checkout') {
            steps {
               git branch: 'main',  url: 'https://github.com/PiyushWS2024/eureak-server.git'
            }
        }

        stage('Compile') {
            steps {
                sh "mvn clean compile"
            }
        }

        stage('Build') {
            steps {
                sh "mvn package"
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t PiyushWS2024/eureak-server:latest .'
            }
        }

       stage('Docker Login') {
    steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
            sh '''
                echo $PASS | docker login -u $USER --password-stdin
            '''
        }
    }
}

        stage('Docker Push') {
            steps {
                sh 'docker push PiyushWS2024/eureak-server:latest'
            }
        }

        stage("Kubernetes Deployment") {
            steps {
                sh '''
                    echo "Deleting old deployment (if exists)..."
                    kubectl delete deployment eureka-server-deployment --ignore-not-found

                    echo "Waiting for cleanup..."
                    sleep 5

                    echo "Applying fresh deployment..."
                    kubectl apply -f eureka-server.yml

                    echo "Waiting for deployment to stabilize..."
                    sleep 10

                    echo "Checking rollout status..."
                    kubectl rollout status deployment eureka-server-deployment
                '''
            }
        }
    }
}
