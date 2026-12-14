pipeline {
    agent any 
    tools {
        nodejs 'NodeJs'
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

          stage("Deployment") {
            steps {
                
                bat '''
                        if exist "C:\\inetpub\\wwwroot\\angularapp" rmdir /q /s "C:\\inetpub\\wwwroot\\angularapp"
                        mkdir "C:\\inetpub\\wwwroot\\angularapp"
                    '''
                bat "C:\\Windows\\System32\\xcopy.exe /E /Y /I dist\\MyApp\\browser\\* C:\\inetpub\\wwwroot\\angularapp\\"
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
