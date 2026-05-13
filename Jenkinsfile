pipeline {
    agent any

    stages {

        stage('Notify Start') {
            steps {
                withCredentials([
                    string(credentialsId: 'telegram-bot-token', variable: 'BOT_TOKEN'),
                    string(credentialsId: 'telegram-chat-id', variable: 'CHAT_ID')
                ]) {
                    sh """
                        curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
                        -d chat_id=$CHAT_ID \
                        -d text="Jenkins build started✅"
                    """
                }
            }
        }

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

    } // ✅ THIS WAS MISSING

    post {

        success {
            withCredentials([
                string(credentialsId: 'telegram-bot-token', variable: 'BOT_TOKEN'),
                string(credentialsId: 'telegram-group-chat-id', variable: 'CHAT_ID')
            ]) {
                sh """
                    curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
                    -d chat_id=$CHAT_ID \
                    -d text="SUCCESS 🎉\\nJob: ${env.JOB_NAME}\\nBuild: #${env.BUILD_NUMBER}"
                """
            }
        }

        failure {
            withCredentials([
                string(credentialsId: 'telegram-bot-token', variable: 'BOT_TOKEN'),
                string(credentialsId: 'telegram-group-chat-id', variable: 'CHAT_ID')
            ]) {
                sh """
                    curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
                    -d chat_id=$CHAT_ID \
                    -d text="FAILED ❌\\nJob: ${env.JOB_NAME}\\nBuild: #${env.BUILD_NUMBER}"
                """
            }
        }
    }
}