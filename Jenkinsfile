pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Git branch to test')
        string(name: 'TEST_PATH', defaultValue: 'tests/', description: 'Test directory')
        string(name: 'MARKER', defaultValue: 'regression', description: 'Pytest marker (optional)')
        string(name: 'EXTRA_ARGS', defaultValue: '', description: 'Extra pytest args (e.g. -n auto -vv)')
    }

    environment {
        VENV = "venv"
        REPORT_DIR = "reports"
    }

    stages {

        stage('Checkout') {
            steps {
                deleteDir() // clean workspace
                git branch: "${params.BRANCH}",
                    url: 'https://github.com/bhagyajkumar/jenkins-learn'
            }
        }

        stage('Setup Environment') {
            steps {
                sh '''
                python3 -m venv $VENV
                . $VENV/bin/activate

                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def cmd = "pytest ${params.TEST_PATH}"

                    if (params.MARKER?.trim()) {
                        cmd += " -m ${params.MARKER}"
                    }

                    cmd += " --junitxml=${REPORT_DIR}/results.xml"
                    cmd += " --html=${REPORT_DIR}/report.html"

                    if (params.EXTRA_ARGS?.trim()) {
                        cmd += " ${params.EXTRA_ARGS}"
                    }

                    echo "Running: ${cmd}"

                    sh """
                    . $VENV/bin/activate
                    mkdir -p ${REPORT_DIR}
                    ${cmd}
                    """
                }
            }
        }
    }

    post {
        always {
            junit 'reports/results.xml'

            publishHTML(target: [
                reportDir: 'reports',
                reportFiles: 'report.html',
                reportName: 'Pytest HTML Report'
            ])
        }

        success {
            echo '✅ All tests passed'
        }

        failure {
            echo '❌ Some tests failed'
        }

        cleanup {
            cleanWs()
        }
    }
}