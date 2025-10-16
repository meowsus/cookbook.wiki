# October 11-16 2025

# Moar and moar and moar UI updates

Here's the final list:

- https://github.com/meowsus/cookbook/pull/80
- https://github.com/meowsus/cookbook/pull/86
- https://github.com/meowsus/cookbook/pull/88
- https://github.com/meowsus/cookbook/pull/89
- https://github.com/meowsus/cookbook/pull/97
- https://github.com/meowsus/cookbook/pull/99
- https://github.com/meowsus/cookbook/pull/110

We'll get Storybook next, so we can get all these components out of the `app/` directory, but now that the Recipe model is in I'm getting itchy to work on the real meat n' potatoes of the project.

# October 10 2025

# User & User Source tickets

I realized that we'll need `User` roles ([ref](https://github.com/meowsus/cookbook/issues/84)) to be able to unlock a `UserSource` table ([ref](https://github.com/meowsus/cookbook/issues/22#issuecomment-3390022782)). The gist being that `User.role === admin` users can delete whatever the heck they want, but Users should only be able to delete sources that they've identified as theirs.

# Moar UI updates

I'm also just sort of taking a break and doing UI work.

# October 9 2025

## Tying the room together

I did a quick pass of layout design. ([ref](https://github.com/meowsus/cookbook/pull/80))

# October 5-6 2025

## Making Sources universal

I addressed [this ticket](https://github.com/meowsus/cookbook/issues/22) a bit. The PR isn't ready because

1. We probably don't want these to ever be deleted
2. A user probably wants to be able to see their own added sources
3. We should probably have a UserSource table
4. God I hate the name "Source"

## Improved extraction spike

I had Claude absolutely ravage [this ticket](https://github.com/meowsus/cookbook/issues/5). It created a scoring algorithm which was deeply flawed and entirely too optimistic. Still noodling on this, but it made me realize that HTML extraction should probably be its own package, so we'll go a workspace monorepo model shortly. ([ref](https://github.com/meowsus/cookbook/issues/69))

## Renovate improvements

I installed the Renovate Auto-approve bot so that patches and minors can be merged automatically. I also set up better guardrails for Renovate to stop it from trying to merge upgrades that cause peer-dependency version warnings. ([ref](https://github.com/meowsus/cookbook/commit/91e344ac9d2d258690049f6649efaff457582697))

# October 4 2025

Took some time off for some existential freakouts, but I'm back now.

## Workflow Woes

Renovate has been working well, besides the fact that I'll need to do some more work to automate merges. Currently, I have to manually approve its PRs and wait for it to merge whenever it feels like it. This process could be improved. ([ref](https://github.com/meowsus/cookbook/issues/53))

One of its PRs started failing. It was the major upgrade for the Setup Node GitHub Action. This caused me to look more critically at the code I had Claude shit out for me. In the end I just reduced the jobs to `format` -> `build`, since `next build` runs the linter (for now, but not in Next 16) and typechecking for us. ([ref](https://github.com/meowsus/cookbook/pull/46))

# September 24-26 2025:

## Add daisyUI

We're now using [daisyUI](https://daisyui.com/components/) which is much more agnostic and far less prescriptive. The only dependency is tailwind. One thing we've lost is the react component abstraction. `<Button variant="destructive" ...>` would be `<button className="btn btn--accent" ...>`, for example. So we have styles but no real design system. I should bring back Storybook now, before we start peppering these classnames around too hard. ([ref](https://github.com/meowsus/cookbook/pull/39))

## Back to Next Safe Action

We're back to using [`next-safe-action`](https://next-safe-action.dev/) after my temper tantrum last week. This form is what I was the missing piece:

```tsx
const { execute, input, isPending, result } = useAction(createSourceAction);
```

`next-safe-action` returns the user's input along with the executable action, pending state, and result. You can snag said input and use it inside of form fields via:

```tsx
defaultValue={((input as FormData)?.get("url") as string) ?? ""}
```

This doesn't work with JavaScript disabled but neither will things like source creation, since they hinge on async API calls. Oh, that reminds me, I should probably run a spike to see if we can ditch the API in favor of server actions and optimistic returns. ([ref](https://github.com/meowsus/cookbook/pull/42))

# September 23 2025:

## Removing ShadCN & Storybook

I don't like ShadCN's dependency on React Hook Form. I just reverted the work [here](https://github.com/meowsus/cookbook/pull/23) in [here](https://github.com/meowsus/cookbook/pull/36).

This comes after last weeks struggle with server actions. No matter what, to leverage ShadCN, I'd need React Hook Form to use their form components. I wrote about the experience [here](https://meowsus.github.io/2025/09/21/Sunday.html). I'm still convinced we can get very far by not using a client-side form validation library and I'd like to run at it again, after reflecting on my first attempt [here](https://github.com/meowsus/cookbook/pull/33).

# September 15-21 2025:

## Hell on earth: React Hook Form plus Next Safe Action

Don't you think for a second I've been snoozing on this. I've been racking my brain to try to figure out how to progressively enhance Next.js forms _while_ using `next-safe-action` and `react-hook-form` with Server Actions. I've been all over the place.

Like, I want client and server side validation. We have a server action that can be supplied to the form's `action` prop. We also have an `onSubmit` prop that should be able to defer to the action _or_ just use the action if JavaScript is disabled.

That's where the thought started. From there things ballooned out. Next.js pretty much says "use basic HTML validation for the client." That's not great. Plus, if your server actions need to be stateful, you need to make them client components anyway, which means they won't work if JavaScript is disabled, _even though they absolutely could_.

I know that I'm missing something simple, but now we have a PR for a lot of crap we only need in about half of the forms. I don't want to think anymore. ([ref](https://github.com/meowsus/cookbook/pull/33))

# September 14 2025:

## Basic design system

While waiting on the Recipe model to merge I chose to explore Shadcn and implement Storybook. This isn't the right time to be doing UI work, but while Joe works on the Recipe bit I'm trying to position ourselves for the best DX and UI possible. ([ref](https://github.com/meowsus/cookbook/pull/23))

## React Hook Form exploration

I did a bit of exploring into the confluence of RHF & `useActionState` (again). `useActionState` is great. There's virtually no boilerplate. Unfortunately it does nothing for client-side validation, forcing a full request to be made before the user can be shown anything. The RHF community is left to create workarounds for its usage with this hook, and there is little consensus on how to best approach the problem of using Zod to supply both frontend and backend validation using these libraries.

Still, I tried a spike and wasn't displeased with the prevailing workaround to this problem. However, when the `CreateSourceForm` submitted I hit a unique constraint error coming from Prisma, which was caught not by the action but by the error boundary. Remembering that the Next docs say to avoid try/catch and throw in server actions I was curious what the best way to handle this was, which is when I stumbled upon `next-safe-action` which helps solve this problem. An added boon is that it has a RHF adapter, so I'm going to try a spike on this tomorrow. ([ref](https://github.com/meowsus/cookbook/issues/10#issuecomment-3289656921))

# September 13 2025:

## Noodling on User -> Source relationship

I wrote up a RFC ticket with some thoughts about whether or not Sources should be tightly coupled to Users. ([ref](https://github.com/meowsus/cookbook/issues/22))

# September 8-12 2025:

Sorry. I did a flurry of manic updates this week. I totally forgot to update the log :wood:.

## Adding error boundaries

Simple, elegant, error boundaries. Fresh from the documentation. ([ref](https://github.com/meowsus/cookbook/pull/20))

## Creating a user after authentication

This being my first rodeo with Auth.js, their documentation misled me into thinking that they handled post-authentication user creation. Upon reflection, that was a goofy assumption, but it took me a while to figure out what was happening, because the `session` object exported from the `auth` function contained a `user` property with some basic information being pulled from the tables that the documentation led me to create. Anyway, I started off by throwing the entire User record into `session.user` but backed out and am now only augmenting the response with the `user.id`, which is really the only thing we care about at this point. ([ref](https://github.com/meowsus/cookbook/pull/17))

## Clean up

These tasks appeared along the road to User -> Source association

### API response types

There was some leftover cruft around API response types, which I addressed and made much simpler. ([ref](https://github.com/meowsus/cookbook/pull/18/files))

### Server action responses

More consistency around how server actions respond. Now the server will respond with an `error` of type `String` and the current, objectified form data to ensure that the form remains filled after it's submitted with invalid data. ([ref](https://github.com/meowsus/cookbook/pull/19))

## User -> Source association

Now Sources belong to a user, the way God intended. ([ref](https://github.com/meowsus/cookbook/pull/21))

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
