pipeline {
    agent any
    options {
        timestamps()
        disableConcurrentBuilds()
    }
    triggers { pollSCM('H/2 * * * *') }
    environment {
        NAME = 'shopcalc-100'
        PORT = '8100'
    }
    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Image') {
            steps { sh 'docker build -t $NAME:$BUILD_NUMBER .' }
        }
        stage('Approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: 'Deploy this build?', ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $NAME || true
                    docker run -d --name $NAME -p $PORT:8080 -e REG_NO=FA23-BSE-100 --restart unless-stopped $NAME:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    A=$(curl -fsS --retry 10 --retry-delay 2 --retry-all-errors "http://localhost:$PORT/score?x=5")
                    B=$(curl -fsS "http://localhost:$PORT/score?x=10")
                    echo "x=5 gave $A, x=10 gave $B"
                    test "$A" = "24"
                    test "$B" = "39"
                '''
            }
        }
    }
    post {
        success { echo 'SUCCESS: shopcalc-100 deployed and verified' }
        failure { echo 'FAILURE: check the failed stage in the log' }
        always { sh 'docker image prune -af' }
    }
}