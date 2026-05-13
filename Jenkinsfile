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
        stage('Test SSH Connection') {
            steps {
                sshagent(['test-server-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no root@139.59.98.145 '
                            echo "SSH connection successful yeeee"
                            whoami
                            hostname
                        '
                    """
                }
            }
        }
    }
}