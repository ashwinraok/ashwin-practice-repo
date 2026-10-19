@Library('my-shared-library@paccar_temp') _

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'config.yml', url: 'https://github.com/ashwinraok/rao-tech-repo.git'
            }
        }
        stage('Prepare WS') {
            steps {
                prepareWorkspace() // Calls the prepare workspace stage
            }
        }

        stage('Build') {
            steps {
                buildStage() // Calls the build stage
            }
        }

        stage('Test') {
            steps {
                testStage() // Calls the test stage
            }
        }

        stage('Clean WS') {
            steps {
                cleanWorkspace() // Calls the clean workspace stage
            }
        }
    }
}
