# Jenkins Pipeline

A minimal starter repository containing a declarative `Jenkinsfile` with a single `Clone` stage, ready to be extended with additional stages (Build, Test, Deploy, etc.).

## Usage in Jenkins

1. Push this repository to your Git remote (GitHub, GitLab, Bitbucket, etc.):
   ```bash
   git remote add origin <your-remote-repo-url>
   git push -u origin main
   ```
2. In Jenkins, create a **New Item** -> select **Pipeline** -> click **OK**.
3. Under **Pipeline**:
   - Set **Definition** to **Pipeline script from SCM**.
   - Set **SCM** to **Git** and enter your repository URL (and credentials if private).
   - Set **Branch Specifier** to `*/main`.
   - Set **Script Path** to `Jenkinsfile`.
4. Save and click **Build Now**.
