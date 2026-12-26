pipeline {
    agent { label 'linux-agent' }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
        disableConcurrentBuilds()
    }

        triggers {
        pollSCM('H/2 * * * *')
    }

    parameters {
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run unit tests?')
    }

    environment {
        IMAGE         = "mahesh0185/demo-app:${BUILD_NUMBER}"
        SONAR_ORG     = 'cloudops-mahesh'
        SONAR_PROJECT = 'cloudops-mahesh_demo-app'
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
        stage('Code Scan') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                                        sh './mvnw -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.organization="$SONAR_ORG" -Dsonar.projectKey="$SONAR_PROJECT" -Dsonar.qualitygate.wait=true'
                }
            }
        }
        stage('Package') {
            steps { sh './mvnw -B -ntp package -DskipTests' }
        }
        stage('Docker Build') {
                        steps { sh 'touch target/*.jar && docker build -t "$IMAGE" .' }
        }
        stage('Image Scan') {
            steps {
                sh 'trivy image --timeout 15m --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE"'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker push "$IMAGE"
                    '''
                }
            }
        }
    }

    post {
        always { sh 'docker logout || true; docker image rm "$IMAGE" || true' }
        success { archiveArtifacts artifacts: 'target/*.jar' }
        failure { echo 'Build failed. Check the stage marked red.' }
    }
}