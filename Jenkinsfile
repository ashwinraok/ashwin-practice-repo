@Library('my-shared-library@paccar_tmp') _

pipeline {
    agent {label 'node2'}

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ashwinraok/rao-tech-repo.git'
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
        ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library$ cd vars/

ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ ls
buildStage.groovy  cleanWorkspace.groovy  prepareWorkspace.groovy  testStage.groovy
ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ cat prepareWorkspace.groovy

def loadYaml() {
    // This needs to be called from within a script block
    return script {
        readYaml file: 'config.yml' // Adjust the path if necessary
    }
}
ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ cat buildStage.groovy

def call() {
    script {
        def config = loadYaml()
        def stageName = config.prepare.stage_name

        sh """
            echo 'This is the ${stageName} stage'
        """
    }
}
ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ cat testStage.groovy
        
def loadYaml() {
    // This needs to be called from within a script block
    return script {
        readYaml file: 'config.yml' // Adjust the path if necessary
    }
}
ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ cat cleanWorkspace.groovy

def call() {
    script {
        def config = loadYaml()
        def stageName = config.build.stage_name

        sh """
            echo 'This is the ${stageName} stage'
        """
    }
}
def loadYaml() {
    // This needs to be called from within a script block
    return script {
        readYaml file: 'config.yml' // Adjust the path if necessary
    }
}

def call() {
    script {
        def config = loadYaml()
        def stageName = config.test.stage_name

        sh """
            echo 'This is the ${stageName} stage'
        """
    }
}
        def loadYaml() {
    // This needs to be called from within a script block
    return script {
        readYaml file: 'config.yml' // Adjust the path if necessary
    }
}

def call() {
    script {
        def config = loadYaml()
        def stageName = config.clean.stage_name

        sh """
            echo 'This is the ${stageName} stage'
        """
        ras275249@denue6ts033:~/jenkins-shared-library/jenkins-shared-library/vars$ cat cleanWorkspace.groovy

    }
}
    }
}
