import groovy.json.JsonOutput

pipeline {
    agent {
        docker {
            image 'oven/bun:1'
            label 'docker-agent'
            args '--network host'
        }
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

        stage('Upload Preview Version') {
            when {
                branch 'master'
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    script {
                        sh '''
                            set -e
                            set -a
                            . "$ENV_FILE"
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
                        def commitSha = env.GIT_COMMIT ?: ''
                        def shortSha = commitSha ? commitSha.take(7) : 'unknown'
                        writeFile file: 'release-manifest.json', text: JsonOutput.prettyPrint(JsonOutput.toJson([
                            schemaVersion: 1,
                            buildNumber: env.BUILD_NUMBER,
                            commitSha: commitSha,
                            shortSha: shortSha,
                            versionId: env.UPLOADED_VERSION_ID,
                            previewUrl: env.PREVIEW_URL ?: null,
                            createdAt: new Date().format("yyyy-MM-dd'T'HH:mm:ss'Z'", TimeZone.getTimeZone('UTC')),
                        ]))
                        archiveArtifacts artifacts: 'release-manifest.json', fingerprint: true
                        echo "Version uploaded -> Version ID: ${env.UPLOADED_VERSION_ID} | Preview URL: ${env.PREVIEW_URL ?: 'N/A'}"
                    }
                }
            }
        }

        stage('Approve Production Cutover') {
            when {
                branch 'master'
            }
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                input(
                    message: "Version ${env.UPLOADED_VERSION_ID} uploaded! Deploy to trungpd.space?\nPreview URL: ${env.PREVIEW_URL ?: 'N/A'}",
                    ok: 'Deploy to Production'
                )
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'master'
            }
            steps {
                withCredentials([file(credentialsId: 'portfolio_env_master', variable: 'ENV_FILE')]) {
                    sh '''
                        set -e
                        set -a
                        . "$ENV_FILE"
                        set +a
                        SHORT_SHA="$(echo "${GIT_COMMIT:-unknown}" | cut -c1-7)"
                        bunx wrangler versions deploy "${UPLOADED_VERSION_ID}@100%" \
                            -y \
                            --message "Jenkins #${BUILD_NUMBER} (${SHORT_SHA})"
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
