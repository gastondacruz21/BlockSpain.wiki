Personal access tokens are the preferred way for third party applications and scripts to authenticate with the GitLab API, if using OAuth2 is not practical.

You can also use them to authenticate against Git over HTTP. They are the only accepted method of authentication when you have [Two-Factor Authentication (2FA)](https://github.com/gastondacruz21/BlockSpain/wiki/Two-Factor-Authentication) enabled.

Once you have your token, using either the `private_token` parameter or the `Private-Token` header.

The expiration of personal access tokens happens on the date you define, at midnight UTC.

## Creating a personal access token

You can create as many personal access tokens as you like from your GitLab profile.

1. Log in to your GitLab account.

1. Go to your **Profile settings**.

1. Go to **Access tokens**.

1. Choose a name and optionally an expiry date for the token.

1. Choose the [desired scopes](#limiting-scopes-of-a-personal-access-token).

1. Click on **Create personal access token**.

1. Save the personal access token somewhere safe. Once you leave or refresh the page, you won't be able to access it again.Creating a personal access token

## Revoking a personal access token

At any time, you can revoke any personal access token by just clicking the respective **Revoke** button under the 'Active personal access tokens' area.

## Limiting scopes of a personal access token

Personal access tokens can be created with one or more scopes that allow various actions that a given token can perform. The available scopes are depicted in the following table.

| Scope | Description |
|-------|-------------|
| `read_user` | Allows access to the read-only endpoints under `/users`. Essentially, any of the `GET` requests in the [Users API](../../api/users.md) are allowed (\[introduced\]\[ce-5951\] in GitLab 8.15). |
| `api` | Grants complete access to the API and Container Registry (read/write) ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/5951) in GitLab 8.15). Required for accessing Git repositories over HTTP when 2FA is enabled. |
| `read_registry` | Allows to read (pull) [container registry](../project/container_registry.md) images if a project is private and authorization is required ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/11845) in GitLab 9.3). |
| `sudo` | Allows performing API actions as any user in the system (if the authenticated user is an admin) ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/14838) in GitLab 10.2). |
| `read_repository` | Allows read-access (pull) to the repository through git clone. |Scope
Description




read_user
Allows access to the read-only endpoints under /users. Essentially, any of the GET requests in the [Users API](https://github.com/gastondacruz21/api/users.md) are allowed ([introduced][ce-5951] in GitLab 8.15).


api
Grants complete access to the API and Container Registry (read/write) ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/5951) in GitLab 8.15). Required for accessing Git repositories over HTTP when 2FA is enabled.


read_registry
Allows to read (pull) [container registry](https://github.com/gastondacruz21/BlockSpain/project/container_registry.md) images if a project is private and authorization is required ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/11845) in GitLab 9.3).


sudo
Allows performing API actions as any user in the system (if the authenticated user is an admin) ([introduced](https://gitlab.com/gitlab-org/gitlab-ce/merge_requests/14838) in GitLab 10.2).


read_repository
Allows read-access (pull) to the repository through git clone.