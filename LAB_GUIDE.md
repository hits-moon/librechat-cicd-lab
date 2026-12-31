# LibreChat CI/CD lab

This fork is a learning lab, not a production deployment. The React client and Express API share one image; MongoDB is a second container. The optional RAG service is disabled in the small-instance lab.

## Pipeline

GitHub Actions runs Lab CI on changes and pull requests. It builds and smoke-tests the image. Successful main-branch builds publish SHA and latest tags to the public GHCR package; pull requests do not publish. Review Actions before relying on a build.

On the lab EC2 host, a systemd timer polls the public latest tag every 15 minutes. It guards free disk and memory, checks Mongo and HTTP health, and attempts to roll back the API image if the new one fails. This is a shallow health check, not a backup or a reversal of database migrations.

Anyone able to write the GHCR package can supply code that runs on the host with access to lab data. Protect package and repository write access. No deployment SSH key is used.

## Operations

Use EC2 Instance Connect in the AWS console to inspect the host. The app binds to 127.0.0.1:3080, so it is not directly reachable from the public internet. No new public port was opened.

Check schedule: `systemctl list-timers --all librechat-lab-deploy.timer`. Read deployment logs: `sudo journalctl -u librechat-lab-deploy.service -n 100 --no-pager`. Check HTTP: `curl -I http://127.0.0.1:3080`.

Pause automatic deployments: `sudo systemctl disable --now librechat-lab-deploy.timer`. Re-enable after review: `sudo systemctl enable --now librechat-lab-deploy.timer`. Stopping the timer does not stop the running containers.

Inspect containers with `sudo docker ps` and available space with `df -h /`. The lab uses named volumes for data. Do not use `docker compose down -v` or prune volumes if data must be preserved. Back up and test restore separately.

## AWS and scope

The lab uses the instance's existing VPC and local Docker storage; no new VPC or S3 bucket was needed or created. The root gp3 volume was expanded from 16 to 24 GiB. Check AWS Billing and Free Tier credits: storage and a running instance may incur charges.

## Practice

Read `.github/workflows/lab-ci.yml`, `Dockerfile` and `compose.lab.yml`. Make a small change on a branch, open a pull request and inspect its checks. After review and merge to main, watch Lab CI publish and the EC2 timer deploy. Try a failing check on a branch; it should not publish.

On the host, `systemctl cat librechat-lab-deploy.service librechat-lab-deploy.timer` shows the units and `sudo cat /usr/local/sbin/librechat-lab-deploy` shows the installed deploy script. These host files are not automatically updated when the repository changes.

The timer updates only the API image. It does not pull the repository or synchronize the host Compose file or `.env`; review and apply configuration changes separately. Never commit real secrets.

The smoke check verifies startup, not a complete chat or provider integration. Configure and test a model provider separately if needed; keep its credentials out of the public repository.
