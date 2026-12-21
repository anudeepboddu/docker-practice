pipeline {
    agent any

    environment {
        REGISTRY   = 'localhost:5000'
        IMAGE_NAME = 'practice-app'
        VERSION    = "${env.BUILD_NUMBER}"
    }

    stages {

        stage('Debug') {
            steps {
                sh 'ls -la package-lock.json'
            }
        }
        stage('Build Single-Stage') {
            steps {
                sh '''
                    docker build -f Dockerfile.single -t ${REGISTRY}/${IMAGE_NAME}:single-${VERSION} .
                '''
            }
        }

        stage('Build Multi-Stage') {
            steps {
                sh '''
                    docker build -f Dockerfile.multi -t ${REGISTRY}/${IMAGE_NAME}:multi-${VERSION} .
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    # Run multi-stage container and hit the endpoint
                    docker run -d -p 3000:3000 --name test-app \
                        ${REGISTRY}/${IMAGE_NAME}:multi-${VERSION}

                    sleep 2

                    # Verify it's responding
                    curl -sf http://localhost:3000 | grep -q "Hello from Docker"

                    # Check image size
                    echo "=== Image Sizes ==="
                    docker images ${IMAGE_NAME} --format "table {{.Repository}}\\t{{.Tag}}\\t{{.Size}}"
                '''
            }
            post {
                always {
                    sh 'docker rm -f test-app || true'
                }
            }
        }

        stage('Push (Optional)') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    docker push ${REGISTRY}/${IMAGE_NAME}:single-${VERSION}
                    docker push ${REGISTRY}/${IMAGE_NAME}:multi-${VERSION}
                    docker tag ${REGISTRY}/${IMAGE_NAME}:multi-${VERSION} ${REGISTRY}/${IMAGE_NAME}:multi-latest
                    docker push ${REGISTRY}/${IMAGE_NAME}:multi-latest
                '''
            }
        }

        stage('Cleanup') {
            when {
                expression { !currentBuild.resultIsBetterOrEqualTo('SUCCESS') }
            }
            steps {
                sh 'docker system prune -f || true'
            }
        }
    }

    post {
        success {
            echo "✅ Build #${env.BUILD_NUMBER} succeeded"
        }
        failure {
            echo "❌ Build #${env.BUILD_NUMBER} failed"
        }
        always {
            sh 'docker rm -f test-app || true'
        }
    }
}   
