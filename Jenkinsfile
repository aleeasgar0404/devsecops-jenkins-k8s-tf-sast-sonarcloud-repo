pipeline {
  agent any
  tools { 
        maven 'Maven_3_9_16'  
    }
   stages{
    stage('CompileandRunSonarAnalysis') {
            steps {	
		sh 'mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=aleeasgar0404_mybugapp-1 -Dsonar.organization=aleeasgar0404 -Dsonar.host.url=https://sonarcloud.io -Dsonar.token=b69b667f13a3e83307448ff9d7600207af24bdd5'
			}
        } 
  }
}
