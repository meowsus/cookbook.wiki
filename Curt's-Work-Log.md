# September 5 2025:

## Pegging the Nodejs verison to 22.19.0

I indicated the correct version of Node for us to use. I'm using `asdf` as my version manager, but in legacy mode so that I can be non-dogmatic as to which VMs people want to use. In any regard, now we should all be using v22.19.0 which is the latest minor LTS version. I also updated documentation. ([ref](https://github.com/meowsus/cookbook/commit/eee39cefcf3343c15ba7e351cd9053d898e04e93))

## Sane guardrails

Now that Joe and I are working together we should probably have some guardrails in place. I'm adding branch protection for the default `main` branch while updating some package scripts to help set up our CI for PRs. These are linting, formatting, and typechecking focused. This way we can protect ourselves from bungles. I think I set this up right. ([ref](https://github.com/meowsus/cookbook/commit/86e2f2e2894b4e445afc95fab3262fa608df1a5b))