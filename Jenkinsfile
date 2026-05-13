pipeline {
    agent any

    environment {
        BOT_TOKEN = credentials('telegram-bot-token')
        CHAT_ID   = credentials('telegram-chat-id')
    }

    stages {

        stage('Notify Start') {
            steps {
                script {
                    sendTelegramMessage("STARTED 🚀\\nJob: ${env.JOB_NAME}\\nBuild: #${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Building...'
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
                            echo "SSH connection successful"
                            whoami
                            hostname
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            script {
                sendTelegramMessage("SUCCESS ✅\\nJob: ${env.JOB_NAME}\\nBuild: #${env.BUILD_NUMBER}")
            }
        }

        failure {
            script {
                sendTelegramMessage("FAILURE ❌\\nJob: ${env.JOB_NAME}\\nBuild: #${env.BUILD_NUMBER}")
            }
        }
    }
}

def sendTelegramMessage(String msg) {
    sh """
        curl -s -X POST "https://api.telegram.org/bot${env.BOT_TOKEN}/sendMessage" \
        -d chat_id=${env.CHAT_ID} \
        -d text="${msg}"
    """
}