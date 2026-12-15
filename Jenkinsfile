pipeline {
    agent any

    stages {
        stage('Building node app') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                withCredentials([
                    file(
                        credentialsId: 'fortinet-ca',
                        variable: 'CA_CERT'
                    )
                ]) {
                sh '''
                    set - e

                    export NODE_EXTRA_CA_CERTS="$CA_CERT"

                    ls -la
                    node --version
                    npm --version
                    npm install -g npm@10.5.2
                    npm cache clean --force
                    npm ci
                    npm run build
                    ls -la
                '''
                }
            }
        }
    }
}
