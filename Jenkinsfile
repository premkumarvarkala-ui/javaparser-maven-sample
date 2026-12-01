
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {

        stage("Clean Workspace") {
            steps {
                cleanWs()
            }
        }

        stage("Git Checkout") {
            steps {
                git branch: 'master',
                    url: 'https://github.com/premkumarvarkala-ui/javaparser-maven-sample.git'
            }
        }

        stage("Maven Version") {
            steps {
                sh 'mvn -version'
            }
        }

        stage("Maven Build") {
            steps {
                sh 'mvn clean package'
            }
        }

        stage("Verify Build") {
            steps {
                sh 'ls -lh target/'
            }
        }

        stage("Nexus Upload") {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x

                        mkdir -p "$WORKSPACE/.m2"

                        cat > "$WORKSPACE/.m2/settings.xml" <<EOF
<settings>
    <servers>
        <server>
            <id>nexus</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASSWORD}</password>
        </server>
    </servers>
</settings>
EOF

                        chmod 600 "$WORKSPACE/.m2/settings.xml"

                        echo "Uploading artifact to Nexus..."

                        mvn -s "$WORKSPACE/.m2/settings.xml" deploy -DskipTests
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Nexus artifact upload completed successfully!'
        }

        failure {
            echo 'Build or Nexus artifact upload failed!'
        }

        always {
            sh 'rm -f "$WORKSPACE/.m2/settings.xml" || true'
        }
    }
}
