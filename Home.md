Welcome to the bean bag wiki!

What does a modern Node.js project need?

# NPM based production project structure

## General principle

Every command should be an NPM command.
So you only have to learn 1 tool that behaves the same in all repositories.

## Git rebase

[Git rebase workflow](https://medium.com/singlestone/a-git-workflow-using-rebase-1b1210de83e5)

## Git hooks

[Git Hooks](https://delicious-insights.com/en/posts/git-hooks-commit/)

Checking things before a commit.

```bash
"pre-commit": "./git-hooks/check-stage.js && ./git-hooks/another-script"
```

- This could clean uncommitted changes.
- Run any other task

## Feature -\> Pull request

## Generators are run

When: Before commit
Use: [Plop](https://github.com/plopjs/plop)

## Code formatting

When: Precommit
[Prettier](https://prettier.io/) ran with [Precise commits](https://www.npmjs.com/package/precise-commits)


## Removing bad things from the codebase

When: Precommit
Use: [Git-Precommit-Checks](https://www.npmjs.com/package/git-precommit-checks)
For example
* console.log
	* development related function calls
	* git merge leftovers

## Commit messages

When: Precommit
Use:[Conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

There is also a package [Comittizen](https://github.com/commitizen/cz-cli) that can provide an interactive ci to it.
These fields could probably fill out the pull request fields.

When should this happen?
If commits should be squashed only when the pull request is opened.
If the commits are not squashed then at every commit.

## Versioning

When: Before pull request
Use: [Standard version](https://www.npmjs.com/package/standard-version)

* Generates changelog
* Can hook into recommit / post commit hook
* Can add git tags
* Can add prefix to tags

## Git squash
When: Before pull request

Squash feature branch commit’s into a single one.
Can be used trough rebase or merge.

## Pull request automation

One option: [https://stackoverflow.com/questions/15302570/automatically-open-a-pull-request-on-github-by-command-line](https://stackoverflow.com/questions/15302570/automatically-open-a-pull-request-on-github-by-command-line)

## Pull request CI

* Build folders are refreshed
* Make sure typescript builds
* Make sure tests run

## Template to generate all new repos

[Project template with Inquirer](https://medium.com/@pongsatt/how-to-build-your-own-project-templates-using-node-cli-c976d3109129)
[Building a project generator](https://medium.com/northcoders/creating-a-project-generator-with-node-29e13b3cd309)

Things to update:
- Dependabot configuration

## Running commands in multiple folders

[Loop](https://www.npmjs.com/package/loop)
[List of Microservices tools](https://app.astralapp.com/dashboard?tag=microservice)

## Dependency checking

Dependabot can handle monorepos with a configuration file.

[Auto magic dependency update](https://medium.com/better-programming/auto-magic-dependency-management-for-monorepo-projects-using-dependabot-f5796f4d6c28)

## Cross platform tools

* Trash instead of rimraf
* cross-env
* open - Opening websites

[More…](https://github.com/bcoe/awesome-cross-platform-nodejs#filesystem)

## Running JEST in monorepos

[Monorepo testing with JEST](http://orlandobayo.com/blog/monorepo-testing-using-jest/)

# TODO

* Release
* Hotfix
* Repo versions
