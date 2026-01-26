pipeline {
    agent any

        stages {
	        stage('Build') {
		            steps {
			                    sh 'gradle clean build'
					                }
							        }

								        stage('Deploy to Tomcat') {
									            steps {
										                    sh '''
												                    copy build\\libs\\*.war "C:\\apache-tomcat-9.0.83\\webapps\\"
														                    '''
																                }
																		        }
																			    }
																			    }

