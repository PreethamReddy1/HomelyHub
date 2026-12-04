
pipeline {
    agent any

    stages {
        stage('Check') {
            steps {
                echo "auto checking done"
            }
        }

        stage('Build') {
            steps {
                echo "build test"
            }
        }

        stage('Docker Build') {
            steps {
                sh ''' 
                    cd frontend &&
                    docker build -t front-end .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f front-end-container || true
                    docker run -d \
                    --name front-end-container \
                    --network connection \
                    -p 5173:5173 \
                    front-end
                '''
            }
        }
    }
}
