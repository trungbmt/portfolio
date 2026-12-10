pipeline {
    agent {
        docker {
            image 'oven/bun:1-alpine'
            label 'docker-agent'
            args '--network host'
        }
    }

    options {
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        NEXT_TELEMETRY_DISABLED = '1'
    }

    stages {
        stage('Install dependencies') {
            steps {
                sh 'bun install --frozen-lockfile'
            }
        }
        stage('Lint') {
            steps {
                sh 'bun run lint'
            }
        }
        stage('Build') {
            steps {
                sh 'bun run build'
            }
        }
    }

    post {
        always {
            deleteDir()
        }
    }
}
