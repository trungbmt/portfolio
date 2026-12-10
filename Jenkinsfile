pipeline {
    agent {
        docker {
            image 'oven/bun:1'
            label 'docker-agent'
            args '--network host'
        }
    }

    parameters {
        booleanParam(
            name: 'ROLLBACK',
            defaultValue: false,
            description: 'Master only: rollback trungpd.space immediately without rebuilding.'
        )
        string(
            name: 'ROLLBACK_VERSION_ID',
            defaultValue: '',
            trim: true,
            description: 'Optional Cloudflare Worker Version ID to rollback to. Leave blank to rollback to the previous deployment.'
        )
    }

    options {
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        NEXT_TELEMETRY_DISABLED = '1'
        NEXT_PUBLIC_BUILD_SHA = "${env.GIT_COMMIT ?: ''}"
    }

    stages {
        stage('Install dependencies') {
            when {
                expression { !params.ROLLBACK }
            }
            steps {
                sh 'bun install --frozen-lockfile'
            }
        }

        stage('Lint') {
            when {
                expression { !params.ROLLBACK }
            }
            steps {
                sh 'bun run lint'
            }
        }

        stage('Build') {
            when {
                expression { !params.ROLLBACK }
            }
            steps {
                sh 'bun run build'
            }
        }

        stage('Upload Preview Version') {
            when {
                allOf {
                    branch 'master'
                    expression { !params.ROLLBACK }
                }
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    script {
                        sh '''
                            set -e
                            cp "$ENV_FILE" .env
                            set -a
                            . ./.env
                            set +a
                            bunx opennextjs-cloudflare build
                            SHORT_SHA="$(echo "${GIT_COMMIT:-unknown}" | cut -c1-7)"
                            bunx wrangler versions upload \
                                --tag "$SHORT_SHA" \
                                --message "Jenkins #${BUILD_NUMBER} (${SHORT_SHA})" \
                                | tee upload.log
                        '''
                        env.UPLOADED_VERSION_ID = sh(
                            script: "sed -n 's/.*Worker Version ID: \\([a-f0-9-]*\\).*/\\1/p' upload.log | head -n 1",
                            returnStdout: true
                        ).trim()
                        env.PREVIEW_URL = sh(
                            script: "sed -n 's/.*Version Preview URL: \\(https:\\/\\/[^ ]*\\).*/\\1/p' upload.log | head -n 1",
                            returnStdout: true
                        ).trim()
                        if (!env.UPLOADED_VERSION_ID) {
                            error('Failed to extract Worker Version ID from wrangler versions upload output.')
                        }
                        echo "Preview ready -> Version ID: ${env.UPLOADED_VERSION_ID} | URL: ${env.PREVIEW_URL}"
                    }
                }
            }
        }

        stage('Approve Production Cutover') {
            when {
                allOf {
                    branch 'master'
                    expression { !params.ROLLBACK }
                }
            }
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                input(
                    message: "Preview ready! Deploy Version ${env.UPLOADED_VERSION_ID} to trungpd.space?\nPreview URL: ${env.PREVIEW_URL ?: 'check upload log'}",
                    ok: 'Deploy to Production'
                )
            }
        }

        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'master'
                    expression { !params.ROLLBACK }
                }
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    sh '''
                        set -e
                        cp "$ENV_FILE" .env
                        set -a
                        . ./.env
                        set +a
                        SHORT_SHA="$(echo "${GIT_COMMIT:-unknown}" | cut -c1-7)"
                        bunx wrangler versions deploy "${UPLOADED_VERSION_ID}@100%" \
                            -y \
                            -m "Jenkins #${BUILD_NUMBER} (${SHORT_SHA})"
                    '''
                }
            }
        }

        stage('Rollback Production') {
            when {
                allOf {
                    branch 'master'
                    expression { params.ROLLBACK }
                }
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    sh '''
                        set -e
                        cp "$ENV_FILE" .env
                        set -a
                        . ./.env
                        set +a
                        if [ -n "${ROLLBACK_VERSION_ID:-}" ]; then
                            bunx wrangler rollback "$ROLLBACK_VERSION_ID" -y -m "Rollback from Jenkins #${BUILD_NUMBER}"
                        else
                            bunx wrangler rollback -y -m "Rollback from Jenkins #${BUILD_NUMBER}"
                        fi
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
