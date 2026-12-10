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
        NEXT_PUBLIC_BUILD_SHA = "${env.GIT_COMMIT ?: ''}"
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
        stage('Deploy to Cloudflare') {
            when {
                branch 'master'
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    sh '''
                        set -e
                        cp "$ENV_FILE" .env
                        set -a
                        . ./.env
                        set +a
                        bun run deploy
                    '''
                }
            }
        }
    }

    post {
        always {
            deleteDir()
        }
    }
}
