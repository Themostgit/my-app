pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo '1. Code GitHub se aa gaya - CI Start'
                echo '2. Ab yahan mvn package chalega - App banegi'
            }
        }
        stage('Docker Build') {
            steps {
                echo '3. Ab yahan docker build chalega - CD Start'
                echo '4. App ka Docker Image banega aur Server par chalega'
            }
        }
        stage('Deploy') {
            steps {
                echo '5. Deploy Ho Gaya! App Live Hai!'
            }
        }
    }
}
