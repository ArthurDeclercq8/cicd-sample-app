pipeline {
    agent any

    environment {
        SSH_PROD = credentials('production-ssh-key')
        PROD_HOST = '192.0.2.10'
        PROD_USER = 'deploy'
    }

    stages {
        stage('Build') {
            steps {
                sh 'bash ./sample-app.sh'
            }
        }

        stage('Deploy to Staging') {
            steps {
                // Staging = Docker-omgeving op de buildserver zelf (infra010)
                sh 'docker stop samplerunning || true'
                sh 'docker rm samplerunning || true'
                sh 'docker run -d --name samplerunning -p 5050:5050 sampleapp'
            }
        }

        stage('Deploy to Production') {
            input {
                message "Deploy naar productie (dmz010)?"
                ok "Ja, deploy"
            }
            steps {
                sh '''
                    # Save de image op infra010
                    docker save sampleapp -o /tmp/sampleapp.tar

                    # Kopieer naar dmz010
                    scp -o StrictHostKeyChecking=no -i $SSH_PROD /tmp/sampleapp.tar ${PROD_USER}@${PROD_HOST}:/tmp/sampleapp.tar

                    # Laad de image op dmz010 en start de container
                    ssh -o StrictHostKeyChecking=no -i $SSH_PROD ${PROD_USER}@${PROD_HOST} \
                      "docker load -i /tmp/sampleapp.tar && \
                       docker stop sampleapp || true && \
                       docker rm sampleapp || true && \
                       docker run -d --name sampleapp -p 8080:5050 sampleapp"
                '''
            }
        }
    }
}