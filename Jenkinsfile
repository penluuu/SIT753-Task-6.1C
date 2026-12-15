pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')}

    environment {
        DIRECTORY_PATH = "${env.WORKSPACE}"
        STAGING_ENVIRONMENT = 'Staging'
        PRODUCTION_ENVIRONMENT = 'Production'}

    stages {
        stage('Build') {
            steps {
                echo "Fetch source code from ${env.DIRECTORY_PATH}"
                echo 'Compile and package the source code'
                echo 'Tool: Maven'}}

        stage('Unit and Integration Tests') {
            steps {
                echo 'Run unit tests to check individual components'
                echo 'Run integration tests to check that components work together'
                echo 'Tools: JUnit and Maven Failsafe'}}

        stage('Code Analysis') {
            steps {
                echo 'Analyse code quality and check coding standards'
                echo 'Tool: SonarQube'}}

        stage('Security Scan') {
            steps {
                echo 'Scan application dependencies for known vulnerabilities'
                echo 'Tool: OWASP Dependency-Check'}}

        stage('Deploy to Staging') {
            steps {
                echo "Deploy the application to ${env.STAGING_ENVIRONMENT}"
                echo 'Tools: Ansible and AWS EC2'}}

        stage('Integration Tests on Staging') {
            steps {
                echo 'Test the application in a production-like environment'
                echo 'Tool: REST Assured'}}

        stage('Deploy to Production') {
            steps {
                echo "Deploy the application to ${env.PRODUCTION_ENVIRONMENT}"
                echo 'Tools: Ansible and AWS EC2'}}}}
