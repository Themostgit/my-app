pipeline {
    agent any
    stages {
        stage('Hello') {
            steps {
                echo 'Hello DevOps! Jenkins chal gaya'
            }
        }
        stage('Build') {
            steps {
                echo 'Ab yahan mvn package chalega'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Ab yahan docker build chalega'
            }
        }
    }
}
