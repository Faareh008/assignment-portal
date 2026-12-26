
pipeline {
    agent {
        label 'ciit-fa23-bse-021-atk-linux'
    }

    environment {
        IMAGE_TAG = "assignment-portal:${BUILD_NUMBER}"
        DOCKERHUB_IMAGE = "faareh21/assignment-portal"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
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
                    echo "Checking Jenkins Agent..."
                    python3 --version
                    git --version
                    docker --version
                    docker compose version
                    echo "Workspace:"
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

        stage('Build') {
            steps {
                sh '''
                    echo "Building Assignment Portal Docker image..."
                    docker build -t "$IMAGE_TAG" .
                    docker images "$IMAGE_TAG"
                '''
            }
        }

        stage('Test with Docker') {
            steps {
                sh '''
                    set +e

                    TEST_CONTAINER="portal-docker-test-${BUILD_NUMBER}"

                    docker rm -f "$TEST_CONTAINER" >/dev/null 2>&1

                    echo "Running tests inside Docker container..."

                    docker run \
                        --name "$TEST_CONTAINER" \
                        "$IMAGE_TAG" \
                        python -m pytest -v \
                        --junitxml=/tmp/docker-junit.xml \
                        --json-report \
                        --json-report-file=/tmp/pytest-report.json

                    TEST_STATUS=$?

                    docker cp \
                        "$TEST_CONTAINER":/tmp/docker-junit.xml \
                        docker-junit.xml

                    COPY_STATUS=$?

                    docker cp \
                        "$TEST_CONTAINER":/tmp/pytest-report.json \
                        pytest-report.json

                    JSON_STATUS=$?

                    docker rm -f "$TEST_CONTAINER" >/dev/null 2>&1

                    if [ "$TEST_STATUS" -ne 0 ]; then
                        exit "$TEST_STATUS"
                    fi

                    if [ "$COPY_STATUS" -ne 0 ] || [ "$JSON_STATUS" -ne 0 ]; then
                        echo "ERROR: Could not collect Docker test reports."
                        exit 1
                    fi
                '''
            }
        }

        stage('Test with Compose') {
            steps {
                sh '''
                    set +e

                    TEST_CONTAINER="portal-compose-test-${BUILD_NUMBER}"

                    docker compose -f compose.yaml build test

                    BUILD_STATUS=$?

                    if [ "$BUILD_STATUS" -ne 0 ]; then
                        exit "$BUILD_STATUS"
                    fi

                    docker rm -f "$TEST_CONTAINER" >/dev/null 2>&1

                    echo "Running tests using Docker Compose..."

                    docker compose -f compose.yaml run \
                        --name "$TEST_CONTAINER" \
                        --no-deps \
                        test \
                        python -m pytest -v \
                        --junitxml=/tmp/compose-junit.xml

                    TEST_STATUS=$?

                    docker cp \
                        "$TEST_CONTAINER":/tmp/compose-junit.xml \
                        compose-junit.xml

                    COPY_STATUS=$?

                    docker rm -f "$TEST_CONTAINER" >/dev/null 2>&1

                    if [ "$TEST_STATUS" -ne 0 ]; then
                        exit "$TEST_STATUS"
                    fi

                    if [ "$COPY_STATUS" -ne 0 ]; then
                        echo "ERROR: Could not collect Compose test reports."
                        exit 1
                    fi
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Both test stages passed."
                    echo "Deploying Assignment Portal using Docker Compose..."

                    docker volume inspect portal-data

                    docker rm -f assignment-portal-deploy >/dev/null 2>&1 || true

                    docker compose -p assignment-portal -f compose.yaml up -d --no-build --force-recreate portal

                    docker compose -p assignment-portal -f compose.yaml ps
                '''
            }
        }

        stage('Health Check Verification') {
            steps {
                sh '''
                    echo "Waiting for Assignment Portal to become healthy..."

                    HEALTHY=false

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            assignment-portal-deploy)

                        echo "Health status: $STATUS"

                        if [ "$STATUS" = "healthy" ]; then
                            echo "Portal is healthy!"
                            HEALTHY=true
                            break
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            echo "ERROR: Portal is unhealthy."
                            docker logs assignment-portal-deploy
                            exit 1
                        fi

                        sleep 5
                    done

                    if [ "$HEALTHY" != "true" ]; then
                        echo "ERROR: Health check timed out."
                        docker logs assignment-portal-deploy
                        exit 1
                    fi

                    echo "Checking HTTP response..."

                    python3 -c "
import urllib.request

response = urllib.request.urlopen(
    'http://host.docker.internal:5000/',
    timeout=10
)

print('HTTP Status:', response.status)

assert response.status == 200

print('Portal HTTP verification successful!')
"
                '''
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    if [ ! -f pytest-report.json ]; then
                        echo "ERROR: JSON report not found."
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

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "Logging in to Docker Hub..."

                        printf '%s' "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        echo "Tagging image with Git commit SHA..."

                        docker tag "$IMAGE_TAG" \
                            "$DOCKERHUB_IMAGE:$REPORT_COMMIT"

                        echo "Pushing image to Docker Hub..."

                        docker push "$DOCKERHUB_IMAGE:$REPORT_COMMIT"

                        echo "Docker Hub push completed successfully."

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            junit(
                testResults: '*-junit.xml',
                allowEmptyResults: true
            )

            archiveArtifacts(
                artifacts: 'pytest-report.json,*-junit.xml',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }
    }
}
