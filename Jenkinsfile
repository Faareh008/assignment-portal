
pipeline {
    agent {
        label 'ciit-fa23-bse-021-atk-linux'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.REPORT_BRANCH = (env.GIT_BRANCH ?: 'main')
                        .replaceFirst('^origin/', '')

                    env.REPORT_COMMIT = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Checking Agent environment..."
                    python3 --version
                    git --version
                    echo "Agent workspace:"
                    pwd
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                catchError(
                    buildResult: 'FAILURE',
                    stageResult: 'FAILURE'
                ) {
                    sh '''
                        .venv/bin/python -m pytest \
                        --json-report \
                        --json-report-file=pytest-report.json
                    '''
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    if [ ! -f pytest-report.json ]; then
                        echo "ERROR: Pytest JSON report was not generated."
                        exit 1
                    fi

                    .venv/bin/python -c "
import json
data = json.load(open('pytest-report.json'))
summary = data.get('summary', {})
print('Total tests:', summary.get('total', 0))
print('Passed:', summary.get('passed', 0))
print('Failed:', summary.get('failed', 0))
print('JSON report generated successfully.')
"
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts(
                    artifacts: 'pytest-report.json',
                    fingerprint: true
                )
            }
        }

        stage('Send Report') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'report-receiver-token',
                        variable: 'REPORT_RECEIVER_TOKEN'
                    )
                ]) {
                    withEnv([
                        'RECEIVER_URL=http://host.docker.internal:5001/report',
                        'GITHUB_REPOSITORY=Faareh008/assignment-portal',
                        "GITHUB_REF_NAME=${env.REPORT_BRANCH}",
                        "GITHUB_SHA=${env.REPORT_COMMIT}",
                        "GITHUB_RUN_ID=${env.BUILD_NUMBER}"
                    ]) {
                        sh '.venv/bin/python send_report.py'
                    }
                }
            }
        }
    }
}
