pipeline {
    agent any 
    tools {
        nodejs 'NodeJS'
    }

    environment {
        CI = 'true'
        // NG_CLI_ANALYTICS = 'false'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
            }
        }

        // stage('Lint') {
        //     steps {
        //         bat 'npm run lint'
        //     }
        // }

        // stage('Test') {
        //     steps {
        //         bat 'npx ng test --no-watch --no-progress --browsers=ChromeHeadless'
        //     }
        // }

        stage('Build') {
            steps {
                bat 'npm run build -- --configuration=production'
            }
        }
    }

    // post {
    //     success {
    //         archiveArtifacts artifacts: 'dist/**/*', fingerprint: true
    //     }
    //     always {
    //         cleanWs()
    //     }
    // }
}
