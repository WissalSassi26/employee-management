pipeline {
   agent any
    triggers { 
    githubPush() 
          } 

    environment {
        BACKEND_IMAGE  = 'emp_backend'
        FRONTEND_IMAGE = 'emp_frontend'
        BACKEND        = 'emp_backend'
        FRONTEND       = 'emp_frontend'
        GIT_REPO       = 'https://github.com/WissalSassi26/employee-management.git'
        JAVA_HOME      = 'C:\\Program Files\\Java\\jdk-17.0.16+8'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: "${GIT_REPO}", credentialsId: 'github-cred'
            }
        }

        stage('Tests unitaires') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
            post {
                always { junit 'emp_backend/target/surefire-reports/*.xml' }
            }
        }

        stage('Tests d\'intégration') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
            post {
                always { junit 'emp_backend/target/surefire-reports/*.xml' }
            }
        }

        stage('Package') {
            steps {
                dir("${BACKEND}") {
                    bat 'mvnw.cmd -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Images') {
            parallel {
                stage('Backend') {
                    steps {
                        dir("${BACKEND}") {
                            bat 'docker build -t %BACKEND_IMAGE%:latest .'
                        }
                    }
                }
                stage('Frontend') {
                    steps {
                        dir("${FRONTEND}") {
                            bat 'docker build -t %FRONTEND_IMAGE%:latest .'
                        }
                    }
                }
            }
        }

        stage('Push Backend') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    bat 'echo %DH_TOKEN%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker tag %BACKEND_IMAGE%:latest %DH_USER%/%BACKEND_IMAGE%:latest'
                    bat 'docker push %DH_USER%/%BACKEND_IMAGE%:latest'
                }
            }
        }

        stage('Push Frontend') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    bat 'echo %DH_TOKEN%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker tag %FRONTEND_IMAGE%:latest %DH_USER%/%FRONTEND_IMAGE%:latest'
                    bat 'docker push %DH_USER%/%FRONTEND_IMAGE%:latest'
                }
            }
        }

        stage('Déploiement') {
            steps {
                bat 'docker compose up -d'
            }
        }
    }
}