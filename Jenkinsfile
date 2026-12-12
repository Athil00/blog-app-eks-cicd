pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        NEXUS_REGISTRY = '172.31.32.62:8082'
        IMAGE_TAG = "jenkins-${BUILD_NUMBER}"
        K8S_NAMESPACE = 'blog-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies and Lint') {
            steps {
                dir('backend') {
                    sh 'npm ci'
                    sh 'npm run lint'
                }

                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run lint'
                    sh 'npm run build'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t blogapp-backend:${IMAGE_TAG} ./backend
                    docker build -t blogapp-frontend:${IMAGE_TAG} ./frontend

                    docker tag blogapp-backend:${IMAGE_TAG} \
                      ${NEXUS_REGISTRY}/blogapp-backend:${IMAGE_TAG}

                    docker tag blogapp-frontend:${IMAGE_TAG} \
                      ${NEXUS_REGISTRY}/blogapp-frontend:${IMAGE_TAG}
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy image --severity HIGH,CRITICAL --exit-code 0 \
                      ${NEXUS_REGISTRY}/blogapp-backend:${IMAGE_TAG}

                    trivy image --severity HIGH,CRITICAL --exit-code 0 \
                      ${NEXUS_REGISTRY}/blogapp-frontend:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Images to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-docker-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASSWORD'
                )]) {
                    sh '''
                        echo "$NEXUS_PASSWORD" | docker login "$NEXUS_REGISTRY" \
                          --username "$NEXUS_USER" --password-stdin

                        docker push ${NEXUS_REGISTRY}/blogapp-backend:${IMAGE_TAG}
                        docker push ${NEXUS_REGISTRY}/blogapp-frontend:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                    kubectl set image deployment/backend \
                      backend=${NEXUS_REGISTRY}/blogapp-backend:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    kubectl set image deployment/frontend \
                      frontend=${NEXUS_REGISTRY}/blogapp-frontend:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    kubectl rollout status deployment/backend \
                      -n ${K8S_NAMESPACE} --timeout=300s

                    kubectl rollout status deployment/frontend \
                      -n ${K8S_NAMESPACE} --timeout=300s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments -n ${K8S_NAMESPACE}
                    kubectl get pods -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout "$NEXUS_REGISTRY" || true'
        }
        success {
            echo 'Blog application pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs for details.'
        }
    }
}
