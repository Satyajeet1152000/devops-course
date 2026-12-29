# 5. Jenkins (Short Demo)

Jenkins is an older CI/CD tool that a company runs on its own servers. Many companies still use it, so it helps to recognise the main ideas. New projects on GitHub usually start with GitHub Actions.

| | GitHub Actions | Jenkins |
| --- | --- | --- |
| Where it runs | GitHub provides the machines | On own servers |
| Setup and updates | Nothing to do | Own work: updates, backups, plugins |
| Pipeline file | `.github/workflows/*.yml` | `Jenkinsfile` |
| Extra functions | Actions | Plugins |
| Good for | Projects on GitHub | Private networks, special machines, existing setups |

## Start Jenkins

```bash
docker run -d --name jenkins \
  -p 127.0.0.1:8080:8080 \
  -v jenkins-data:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21
```

The volume is important. Without it, all jobs and settings are lost when the container is replaced.

Wait about a minute, then read the first password:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

1. Open `http://localhost:8080` and enter the password.
2. Choose **Install suggested plugins**.
3. Create an admin user.

## Create a pipeline

1. Click **New Item**, enter `demo`, choose **Pipeline**, then **OK**.
2. Scroll to **Pipeline**, keep *Pipeline script*, and paste this:

```groovy
pipeline {
    agent any

    parameters {
        string(name: 'VERSION', defaultValue: '1.0', description: 'Version to release')
    }

    stages {
        stage('Build') {
            steps {
                sh 'mkdir -p dist && echo "App version $VERSION" > dist/app.txt'
            }
        }
        stage('Test') {
            steps {
                sh 'grep -q "App version" dist/app.txt'
            }
        }
        stage('Deploy') {
            when { expression { params.VERSION != '1.0' } }
            steps {
                sh 'echo "Deploying: $(cat dist/app.txt)"'
            }
        }
    }

    post {
        success { archiveArtifacts artifacts: 'dist/*' }
        failure { echo 'The pipeline failed' }
        always  { deleteDir() }
    }
}
```

3. Click **Save**, then **Build Now**.
4. Open the build number and **Console Output** to read the log.

After the first build, the button is called **Build with Parameters**. Start it with version `2.0`, and the *Deploy* stage runs too.

**Make it fail:** change the test to `grep -q "Something else" dist/app.txt` and build again. *Deploy* is skipped, just as in GitHub Actions.

## The words compared

| Jenkins | GitHub Actions |
| --- | --- |
| `pipeline` | Workflow |
| `agent` | `runs-on` |
| `stage` | Roughly a job, or a group of steps |
| `sh` | `run` |
| `when` | `if` |
| `post` | Steps with `if: always()` or `if: failure()` |
| Credentials | Secrets |
| Controller and agents | GitHub and runners |

One difference is easy to miss: stages usually run on the **same** machine and share files, while GitHub Actions jobs do not.

## What a real `Jenkinsfile` looks like

In real projects, the file is saved in Git, and Jenkins reads it from there. For `notes-app` it could look like this. It is shown for reading only: it needs the *Docker Pipeline* plugin and an agent with Docker, which the demo container does not have.

```groovy
pipeline {
    agent any
    environment {
        IMAGE = "registry.example.com/notes-app:${env.GIT_COMMIT}"
    }
    stages {
        stage('Test') {
            agent {
                docker {
                    image 'node:26-alpine'
                    reuseNode true
                }
            }
            environment { HOME = '/tmp' }
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }
        stage('Build and publish') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'registry',
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_PASSWORD'
                )]) {
                    sh '''
                        docker build -t "$IMAGE" .
                        echo "$REGISTRY_PASSWORD" | docker login registry.example.com \
                          -u "$REGISTRY_USER" --password-stdin
                        docker push "$IMAGE"
                    '''
                }
            }
        }
    }
}
```

The structure is familiar: test, build, publish, with the commit as the version. Single quotes in `sh '...'` matter, because the shell then reads the secret. With double quotes, Jenkins would paste the value into the script.

`when { branch 'main' }` works in a *Multibranch Pipeline* job, which finds branches and pull requests by itself.

## Running Jenkins safely

- Never open Jenkins to the whole internet. It holds the passwords for deployments.
- Update Jenkins **and** its plugins regularly.
- Install only the plugins that are needed.
- Back up `/var/jenkins_home`.
- Run builds on separate agents, not on the main Jenkins server.

This list also explains why many teams moved to hosted tools: there is less to look after.

## Clean up

```bash
docker rm -f jenkins
docker volume rm jenkins-data
```

## Practice

1. Add a stage called `Lint` that runs at the same position as `Test`. In which order do the stages run?
2. Translate this step to Jenkins: `- run: npm audit --audit-level=high`.
3. A company has code that may never leave its own network. Why might it choose Jenkins?

<details>
<summary>Answers</summary>

1. Stages run from top to bottom, one after another, unless they are placed inside a `parallel` block.
2. `sh 'npm audit --audit-level=high'` inside `steps`.
3. Jenkins can run completely inside that network. GitHub Actions with self-hosted runners is another option, but GitHub still controls the pipeline from outside.

</details>

## Summary

- Jenkins runs on own servers and needs regular care.
- A `Jenkinsfile` has the same ideas as a workflow: stages, conditions and secrets.
- Knowing one CI/CD tool well makes the others easy to learn.

**Next:** [Practice project](06-practice-project.md)
