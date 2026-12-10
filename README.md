# CI/CD Pipeline: Flask API on AWS ECS Fargate

![CI](https://github.com/saku256/devops-cicd-pipeline/actions/workflows/ci.yml/badge.svg)

A fully automated CI/CD pipeline that takes a containerized Flask REST API from `git push` to a live deployment on AWS, with no manual steps in between.

Every push to `main` runs tests, builds a Docker image, pushes it to Amazon ECR, and redeploys the live ECS Fargate service.

---

## Architecture

```
 Developer
    |  git push
    v
 GitHub  ──►  GitHub Actions
                 |
                 |  1. build-and-test      (install deps, start app, curl /health)
                 |  2. build-and-push-ecr  (docker build, tag :<commit-sha> and :latest, push)
                 |  3. deploy-to-ecs       (aws ecs update-service --force-new-deployment)
                 v
            Amazon ECR  ──►  Amazon ECS (Fargate)  ──►  Public endpoint (:5000)
```

> 📌 *Add your architecture diagram image here, e.g. `docs/architecture.png`.*

## Tech Stack

| Layer | Tool |
|---|---|
| Application | Python 3.12, Flask |
| Containerization | Docker |
| Registry | Amazon ECR |
| CI/CD | GitHub Actions |
| Compute | Amazon ECS on Fargate (serverless) |
| Auth | IAM user + GitHub Secrets |

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check, returns status and version |
| GET | `/tasks` | List all tasks |
| POST | `/tasks` | Create a task (`{"title": "..."}`) |

Example:
```bash
curl http://<public-ip>:5000/health
# {"status": "ok", "version": "v2"}

curl -X POST http://<public-ip>:5000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Deployed to ECS"}'
```

## Run Locally

```bash
git clone https://github.com/saku256/devops-cicd-pipeline.git
cd devops-cicd-pipeline

# Option 1: Python
python -m venv venv
source venv/bin/activate        # Windows (PowerShell): venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py

# Option 2: Docker
docker build -t devops-cicd-pipeline .
docker run -p 5000:5000 devops-cicd-pipeline
```

Then visit `http://localhost:5000/health`.

## CI/CD Pipeline

Defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Jobs run in sequence, and each one is gated on the previous one passing:

1. **build-and-test**: installs dependencies, starts the app, and fails the run if `/health` doesn't respond.
2. **build-and-push-ecr**: builds the image and pushes it to ECR, tagged with the commit SHA (traceability) and `latest` (what ECS runs).
3. **deploy-to-ecs**: forces a new ECS deployment so the running service picks up the new image.

Steps 2 and 3 only run on pushes to `main`, not on pull requests.

### Required GitHub Secrets

| Secret | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM user credentials for the pipeline |
| `AWS_SECRET_ACCESS_KEY` | IAM user credentials for the pipeline |

## AWS Setup (summary)

- **ECR**: private repository `devops-cicd-pipeline`
- **ECS cluster**: `devops-cicd-cluster` (Fargate)
- **Task definition**: 0.25 vCPU / 0.5 GB, container port 5000, image referenced by the **`:latest` tag**
- **Service**: 1 desired task, public IP enabled, security group allowing inbound TCP 5000
- **IAM**: dedicated pipeline user with a custom least-privilege policy, scoped to one ECR repository (push) and one ECS service (redeploy)
- **Config**: `APP_VERSION` is set as an environment variable in the task definition, not in code

## Rollback

Each change to the ECS task definition creates a new immutable revision, so rolling back means pointing the service at an older revision (ECS console → service → Update service → pick the revision). This was tested live: `APP_VERSION=v3-env` on the new revision, then back to revision 1.

Note: because the current revisions all use the `:latest` image tag, this rolls back *configuration*. Rolling back *code* needs commit-SHA image tags, listed below as an improvement.

## Lessons Learned

- **A green pipeline doesn't guarantee a correct deployment.** The pipeline ran green while still serving stale code, because the ECS task definition was pinned to an image *digest* instead of the `:latest` *tag*. `--force-new-deployment` restarts tasks under the existing task definition and never re-resolves what `latest` points to. Switching the task definition to reference the tag fixed it.
- **Read the log down to the exact command.** A failed `docker push` traced back to a single missing `latest` after a colon in the workflow YAML. Drilling from run, to job, to step, to the resolved command found it in minutes.
- **Always verify live behavior, not just automation status.** Each deployment was confirmed by curling the running service.
- **The pipeline gate worked as designed.** A misordered line in `app.py` made `build-and-test` fail with a `NameError`, so the build, push and deploy jobs were skipped and production was never touched.

## Cost Notes

Built to stay within AWS free-tier limits. The ECS service is scaled to **0 desired tasks** when not in use, since Fargate bills for running tasks. ECR storage for this image is well under the 500 MB free allowance.

## Possible Improvements

- Use GitHub OIDC (short-lived credentials) instead of long-lived IAM access keys
- Add an Application Load Balancer for a stable URL and health-based routing
- Add proper unit tests (pytest) beyond the `/health` smoke test
- Pin the task definition to the commit-SHA tag and register a new revision per deploy, for clean rollbacks
- Provision all of the above with Terraform (planned as a separate project)

## Author

**Sakshi Kulkarni**
[GitHub](https://github.com/saku256) · [LinkedIn](#)