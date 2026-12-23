pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Clone Java App') {
            steps {
                dir('app') {
                    git branch: 'main',
                        url: 'https://github.com/charikajana/OpenionPoll.git'
                }
            }
        }

        stage('Build') {
            steps {
                dir('app') {
                    script {
                        if (isUnix()) {
                            sh 'mvn clean package'
                        } else {
                            bat 'mvn clean package'
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}
