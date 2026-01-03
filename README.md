# Bookstore API

A minimal Spring Boot REST API to demonstrate CI/CD with Jenkins and GitHub.

## Build & Run

```bash
mvn -B clean test
mvn -B package
java -jar target/bookstore-1.0.0-SNAPSHOT.jar
```

## Endpoints
- `GET /books`
- `GET /books/{id}`
- `POST /books` {"title","author"}
- `PUT /books/{id}` {"title","author"}
- `DELETE /books/{id}`
- Health: `GET /actuator/health`

## CI Pipeline
See `Jenkinsfile` (checkout → build & test → package).

## Deploy via SSH (Jenkins)
- Where: Jenkins UI → `Manage Jenkins` → `Credentials` → `(System)` → `Global credentials (unrestricted)` → `Add Credentials`.
- Kind: `SSH Username with private key`; Scope: `Global`.
- Username: deploy user on the target server (e.g., `deploy`).
- Private Key: paste the private key (PEM/OpenSSH) or choose Jenkins-managed file.
- ID: set a clear ID (e.g., `deploy-ssh-key`) — you'll reference this in the pipeline.

### Pipeline usage (Linux agent)
Add a deploy stage using `sshagent`:

```groovy
pipeline {
	agent any
	stages {
		stage('Build & Test') { steps { sh 'mvn -B clean test' } }
		stage('Package') {
			steps {
				sh 'mvn -B -DskipTests package'
				archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
			}
		}
		stage('Deploy') {
			environment {
				DEPLOY_HOST = 'your.server.com'
				DEPLOY_USER = 'deploy'
			}
			steps {
				sshagent(credentials: ['deploy-ssh-key']) {
					sh 'scp -o StrictHostKeyChecking=no target/*.jar ${DEPLOY_USER}@${DEPLOY_HOST}:/opt/bookstore/'
					sh 'ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${DEPLOY_HOST} "systemctl --user restart bookstore.service"'
				}
			}
		}
	}
}
```

### Notes
- Ensure Jenkins has the `SSH Agent` plugin enabled for `sshagent`.
- Manage host keys: `Manage Jenkins` → `Configure Global Security` → SSH Host Key Verification, or pre-populate `known_hosts` on the agent.
- For Windows agents, use `bat`/`powershell` steps and ensure OpenSSH (`ssh`, `scp`) is available.
