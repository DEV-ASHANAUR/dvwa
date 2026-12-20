pipeline {
  agent {
    docker {
      image 'node:22.23.4'
    }
  }
  environment {
    ATHENA_ACA_API_URL = credentials('ATHENA_ACA_API_URL')
    ATHENA_ACA_API_KEY = credentials('ATHENA_ACA_API_KEY')
  }
  stages {
    stage('SAST') {
      when {
        anyOf {
          branch 'master'
          changeRequest target: 'master'
        }
      }
      steps {
        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
          sh '''
          branch="${CHANGE_BRANCH:-$BRANCH_NAME}"
          branch="${branch#origin/}"
          mkdir -p results
          export ATHENA_ACA_RESULT_FILE="results/sast.json"
          npx --yes athena-aca@0.1.7 ci scan --repository-type jenkins --repository-url "$GIT_URL" --modules sast --branch "$branch" --commit-sha "$GIT_COMMIT" --gate sast=high
          '''
        }
      }
    }
    stage('Secrets') {
      when {
        anyOf {
          branch 'master'
          changeRequest target: 'master'
        }
      }
      steps {
        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
          sh '''
          branch="${CHANGE_BRANCH:-$BRANCH_NAME}"
          branch="${branch#origin/}"
          mkdir -p results
          export ATHENA_ACA_RESULT_FILE="results/secrets.json"
          npx --yes athena-aca@0.1.7 ci scan --repository-type jenkins --repository-url "$GIT_URL" --modules secrets --branch "$branch" --commit-sha "$GIT_COMMIT" --gate secrets=high
          '''
        }
      }
    }
    stage('IaC') {
      when {
        anyOf {
          branch 'master'
          changeRequest target: 'master'
        }
      }
      steps {
        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
          sh '''
          branch="${CHANGE_BRANCH:-$BRANCH_NAME}"
          branch="${branch#origin/}"
          mkdir -p results
          export ATHENA_ACA_RESULT_FILE="results/iac.json"
          npx --yes athena-aca@0.1.7 ci scan --repository-type jenkins --repository-url "$GIT_URL" --modules iac --branch "$branch" --commit-sha "$GIT_COMMIT" --gate iac=high
          '''
        }
      }
    }
    stage('SCA') {
      when {
        anyOf {
          branch 'master'
          changeRequest target: 'master'
        }
      }
      steps {
        catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
          sh '''
          branch="${CHANGE_BRANCH:-$BRANCH_NAME}"
          branch="${branch#origin/}"
          mkdir -p results
          export ATHENA_ACA_RESULT_FILE="results/sca.json"
          npx --yes athena-aca@0.1.7 ci scan --repository-type jenkins --repository-url "$GIT_URL" --modules sca --branch "$branch" --commit-sha "$GIT_COMMIT"
          '''
        }
      }
    }
    stage('Summary') {
      when {
        anyOf {
          branch 'master'
          changeRequest target: 'master'
        }
      }
      steps {
        sh 'npx --yes athena-aca@0.1.7 ci summary results'
      }
    }
  }
}
