## Commands

### Error

`on_error:abort`

Stop executing the script if an error occurs. This is the default behaviour.

`on_error:continue`

Report when errors occur but continue the script execution.

`on_error:suppress`

Do not report errors and continue the script execution.

`on_error:log "<FILE NAME>"`

Report when errors occur and log them to `FILE NAME`, but continue the script execution.

### Shell

`shell:do "<COMMAND>"`

Execute a command with the current `$SHELL`.

### Version

`version:file "<FILE NAME>"`

Read the current version from the specified file, sets `$VERSION` and `$VERSION_FILE`.

`version:read "<FILE NAME>", "<VAR NAME>"`

Read a version string from the specified file and sets `$<VAR_NAME>` with it.

`version:parser "<EXPRESSION>"`

Set the regular expression used by `version:file` and `version:read` to parse the version string. Default to `[Vv]ersion\\s*=\\s*['\"]([\\d\\.ab]+)[\"']`.

Read the version from the specified file and sets `$<VAR_NAME>`.

`version:from_user`

Ask the user for a new version, updates `$VERSION` and `$VERSION_FILE` with the new value.

`version:from_git`

Initialize `$VERSION` with the current git tag.

### Git

`git:changelog`

Print a markdown changelog with the changes from the current tag.

`git:create_tag $VERSION` or `git:create_tag "<VERSION>"`

Create and push a new git tag.

### Docker

`docker:repository "<REPOSITORY URL>"`

Set the repository URL for pushing docker images.

`docker:build "<IMAGE NAME>", "<PATH>", "<TAG>"`

Build a docker image from a given path and tag it with the specified tag.

`docker:create_tag "<IMAGE NAME>", "<SOURCE TAG>", "<TARGET TAG>"`

Create and push a new tagged image from a source tag.

`docker:push "<IMAGE>/<TAG>"`

Push an existing tagged image.