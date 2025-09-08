# September 7 2025:

## Adding seed data

It's not necessary now, but while I wait for Joe to complete the next chunk of the core functionality ([here](https://github.com/meowsus/cookbook/issues/1)) I'm looking for some quick overall healthy DX wins. Having seeds in here early seems like a good choice, especially before we add another, interconnected model. ([ref](https://github.com/meowsus/cookbook/pull/15))

## Adding magic link authentication

This is way overkill at the moment, but if we ever want to host this thing anywhere, we'll need it. I'm opting for a docker container that runs `smtp4dev` for right now, and using `nodemailer` to fire off the magic links. ([ref](https://github.com/meowsus/cookbook/pull/16)) 

# September 6 2025:

## Improving API responses

I wanted the API to respond consistently, but went back and forth on the implementation. I landed on a consistent, semantic HTTP response where 2xx returns the data and 4xx/5xx returns an error code and potentially a validation object. I used Claude to validate my assumptions about API design. ([ref](https://github.com/meowsus/cookbook/pull/13))

## Improving form validation responses

Similar to the API responses, I wanted to use `flattenErrors` over `treeifyErrors`. It makes things a lot clearer on the frontend, dividing between form-level and field-level errors. ([ref](https://github.com/meowsus/cookbook/pull/14))

## More branch improvements 

I made some changes to the way we are managing PRs. I'm enforcing a linear history in `main` via squashing or rebasing. I just futzed around in the repo settings and hopefully it won't cause any issues. It's like every time I turn away, when I look back GitHub's settings have become more confusing than ever.

# September 5 2025:

## Pegging the Nodejs verison to 22.19.0

I indicated the correct version of Node for us to use. I'm using `asdf` as my version manager, but in legacy mode so that I can be non-dogmatic as to which VMs people want to use. In any regard, now we should all be using v22.19.0 which is the latest minor LTS version. I also updated documentation. ([ref](https://github.com/meowsus/cookbook/commit/eee39cefcf3343c15ba7e351cd9053d898e04e93))

## Sane guardrails

Now that Joe and I are working together we should probably have some guardrails in place. I'm adding branch protection for the default `main` branch while updating some package scripts to help set up our CI for PRs. These are linting, formatting, and typechecking focused. This way we can protect ourselves from bungles. I think I set this up right. ([ref](https://github.com/meowsus/cookbook/commit/86e2f2e2894b4e445afc95fab3262fa608df1a5b))