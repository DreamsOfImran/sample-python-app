
pipeline {
  agent none

  stages {
    stage('Build') {
      agent { label 'agent-1' }
      steps {
        echo "===BUILD STAGE==="
        sh 'echo "Running on: $(hostname)"'
        stash name: 'source', includes: '**'
      }
    }

    stage('Test') {
      agent { label 'agent-2' }
      steps {
        echo "===Test Stage==="
        sh 'echo "Running on: $(hostname)"'
        unstash 'source'
        sh 'python3 -m pytest test_app.py -v'
      }
    }

    stage('Parallel Checks') {
      parallel {
        stage('Syntax Check') {
          agent { label 'agent-1' }
          steps {
            unstash 'source'
            sh 'python3 -m py_compile app.py && echo "Syntax OK"'
          }
        }

        stage("Additional Tests") {
          agent { label 'agent-2' }
          steps {
            unstash 'source'
            sh 'python3 -m pytest test_app.py -v --tb=short'
          }
        }
      }
    }

    stage('Deploy') {
      agent { label 'agent-1' }
      steps {
        echo "===Deploy Stage==="
      }
    }
  }

  post {
    success { echo "Pipeline Passed!" }
    failure { echo "Pipeline failed!" }
  }
}
