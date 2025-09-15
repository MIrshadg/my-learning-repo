pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "Running build... (currently only README.md exists)"
                sh 'ls -l'
                sh 'cat README.md'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
