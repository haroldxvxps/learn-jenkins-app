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
                sh '''
                    set - e

                    echo "Installing CA certificates..."
                    apk add --no-cache ca-certificates

                    echo "Configuring Fortinet certificate..."
                    cp dind/fortinet-corporate-certificate.crt \
                       /usr/local/share/ca-certificates/fortinet-corporate-certificate.crt

                    update-ca-certificates

                    export NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
                    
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
