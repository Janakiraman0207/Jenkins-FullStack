
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Install Dependencies') {
            steps {
                dir('backend') {
                    sh 'npm install'
                }
            }
        }

        stage('Start Application') {
            steps {
                dir('backend') {
                    sh 'pkill node || true'
                    sh 'nohup npm start > app.log 2>&1 &'
                }
            }
        }
    }
}
