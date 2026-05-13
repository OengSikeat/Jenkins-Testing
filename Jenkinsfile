pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Buildingggghghhhh...'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
            }
        }
        stages {
                stage('Test SSH Connection') {
                    steps {
                        sshagent(['test-server-ssh']) {
                            sh """
                                ssh -o StrictHostKeyChecking=no root@165.22.58.78 '
                                    echo "SSH connection successful"
                                    whoami
                                    hostname
                                '
                            """
                        }
                    }
                }
            }
    }
}