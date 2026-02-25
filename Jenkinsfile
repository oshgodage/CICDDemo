pipeline {
    agent any

    environment {
        // Set these in Jenkins credentials or environment
        // DOCKER_REGISTRY = 'your-registry.io'
        // IMAGE_NAME = 'demo-react-cicd'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building React application...'
                sh 'npm ci'
                sh 'npm run build'
                echo 'Build completed. Artifacts in dist/'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'npm run test'
                echo 'Tests passed.'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t demo-react-cicd:${BUILD_NUMBER} -t demo-react-cicd:latest .'
                echo 'Docker image built.'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy phase - run container from built image'
                sh '''
                    docker stop demo-react-app || true
                    docker rm demo-react-app || true
                    docker run -d --name demo-react-app -p 8080:80 demo-react-cicd:latest
                '''
                echo "Deployed. App available at http://localhost:8080"
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded.'
        }
        failure {
            echo 'Pipeline failed.'
        }
        always {
            echo 'Pipeline finished.'
        }
    }
}
