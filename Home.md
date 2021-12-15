Welcome to the portal-compose wiki!

## Things to consider

### Use build cache to reduce number of layers that need to be pulled
Caching and docker-compose don't play well together. [See workaround](https://github.community/t/use-docker-layer-caching-with-docker-compose-build-not-just-docker/156049). Currently there is no caching configured at all, so everything is pulled each time.


### Secrets
Where to store the [secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)? Are environment secrets really the best place?

Currently, using docker-compose, these secrets are stored in the "test" GitHub [environment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) of the project. The "test" environment is referenced in .github/workflows/main.yml

Do docker swarm or kubernetes provide a better alternative for handling secrets? Without overstretching the use case?

### External runner?
Perhaps setup an external runner (and use a Linux container like on the server instead of Ubuntu).
Docker and GitHub accounts have limits on pulls, so optimize the workflow so as to not hit the limits [De St Paer-Gotch, 2020].


## Readings
[Ben De St Paer-Gotch (2020). Best practices for using Docker Hub for CI/CD](https://www.docker.com/blog/best-practices-for-using-docker-hub-for-ci-cd/) (Docker)

[Configure GitHub Actions](https://docs.docker.com/ci-cd/github-actions/) (Docker)

[About continuous integration](https://docs.github.com/en/actions/automating-builds-and-tests/about-continuous-integration) (GitHub).

