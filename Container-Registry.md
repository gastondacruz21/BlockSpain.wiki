# Container Registry

With the Docker Container Registry integrated into GitLab, every project can have its own space to store its Docker images.

> Learn more about [Container Registry](https://github.com/gastondacruz21/BlockSpain/wiki/GitLab-Container-Registry).
No container images stored for this project. Add one by following the instructions above.


***

## How to use the Container Registry

First log in to GitLab’s Container Registry using your GitLab username and password. If you have [2FA enabled](https://gitlab.bfa.ar/help/user/profile/account/two_factor_authentication) you need to use a [personal access token](https://gitlab.bfa.ar/help/user/profile/account/two_factor_authentication#personal-access-tokens):

`docker login registry.gitlab.bfa.ar:5000`

You can also use a [deploy token](https://gitlab.bfa.ar/help/user/project/deploy_tokens/index#read-container-registry-images) for read-only access to the registry images.


Once you log in, you’re free to create and upload a container image using the common build and push commands

`docker build -t registry.gitlab.bfa.ar:5000/blockchain/docs .`
`docker push registry.gitlab.bfa.ar:5000/blockchain/docs`

**Use different image names**
GitLab supports up to 3 levels of image names. The following examples of images are valid for your project:

`registry.gitlab.bfa.ar:5000/blockchain/docs:tag`
`registry.gitlab.bfa.ar:5000/blockchain/docs/optional-image-name:tag`
`registry.gitlab.bfa.ar:5000/blockchain/docs/optional-name/optional-image-name:tag`