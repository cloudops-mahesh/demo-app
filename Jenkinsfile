pipeline {
    agent { label 'linux-agent' }

    options {
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run unit tests?')
    }

    stages {
        stage('Compile') {
            steps { sh './mvnw -B -ntp clean compile' }
        }
        stage('Unit Test') {
            when { expression { params.RUN_TESTS } }
            steps { sh './mvnw -B -ntp test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps { sh './mvnw -B -ntp package -DskipTests' }
        }
    }

    post {
        success { archiveArtifacts artifacts: 'target/*.jar' }
        failure { echo 'Build failed. Check the stage marked red.' }
    }
}