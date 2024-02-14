Welcome to the netflix-project wiki!
=====================================

Netflix pipeline code:
---------------------

pipeline {
    agent {
        label 'slave 1'
    }

    stages {
        stage ('checkout') {
            steps {
                git 'https://devopsbyraham/java-jenkins-project.git'
            }
        }
        stage ('build') {
            steps {
                sh 'mvn complie'
            }
        }
        stage ('test') {
            steps {
                sh 'mvn test'
            }
        }
        stage ('code quality') {
            steps {
                sh '''
                   mvn 
                     -
                     -
                     -
                '''
            }
        }
        stage ('artifact') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage ('deploy') {
            steps {
                deploy adapters:[
                    tomcat9(
                        credentialsId: '<credentials of tomcat Id>',
                        path: '',
                        url: 'http://<public ip>:8080'
                    )
                ],
                contextPath: 'netflix',
                war: 'target/*.war'
            }
        }
    }
}