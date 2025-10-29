pipeline {
  agent any
  stages {
    stage('plan') {
      steps {
        echo 'plan for the app development'
      }
    }

    stage('code') {
      steps {
        echo 'develop the code'
      }
    }

    stage('build') {
      parallel {
        stage('build') {
          steps {
            echo 'build the application'
          }
        }

        stage('test') {
          steps {
            echo 'test the application'
          }
        }

        stage('release') {
          steps {
            echo 'release the application'
          }
        }

        stage('deploy') {
          steps {
            echo 'deploy the application'
          }
        }

        stage('operate') {
          steps {
            echo 'operate the application'
          }
        }

      }
    }

  }
}