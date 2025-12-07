pipeline {
    agent any 
    
    stages { 
        stage('SCM Checkout') {
            steps {
                retry(3) {
                    git branch: 'main', url: 'https://github.com/RavinduBalauriya/CI-CD-Pipeline-.git'
                }
            }
        }
        stage('Build Docker Image') {
            steps {  
                bat 'docker build -t ravindu2000/nodeapp-cuban:%BUILD_NUMBER% .'
            }
        }
        stage('Login to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'test-docker', variable: 'testdocker')]) {
                    script {
                        bat "docker login -u ravindu2000 -p %testdocker%"
                    }
                }
            }
        }
         stage('Push Image') {
            steps {
                bat 'docker push ravindu2000/nodeapp-cuban:%BUILD_NUMBER%'
            }
        }
    }
    post {
        always {
            bat 'docker logout'
        }
    }
}