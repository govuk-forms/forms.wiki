https://github.com/XGovFormBuilder/digital-form-builder

# [Draft] User based forms spike update

PR based on this spike can be found [here](https://github.com/alphagov/digital-form-builder/pull/3)

## Changes required

The PR goes into more detail, in short:

- Add an external API for storing forms
  - Note: Whilst this isn't strictly required, it's a bit easier to manage user based forms via an authenticated API
- Create a method for storing a token to authenticate against the API that also identifies which user
- Create the code for persisting to this API in the XGov-Designer
- Create the code for connecting the runner to the API, rather than depending on locally stored forms

## Thoughts on adding user based forms to the XGov form builder

- Not too difficult to do, adding the API layer and interactions is fairly simple for storing forms
  - (Aside: We should commit this API Persistence code back to the main repo as it would be useful for other people)
- One thing missing is the publish workflow for the runner to interact with
  - This can be added separate to the xgov builder though, expanding the API to have a "publish" endpoint, as well as a PUT update for 
    just the general form. As the designer doesn't currently have a clear concept of "publishing" vs "Saving" it leaves it to the API 
    to implement as they want
- The runner is solid, we'd want to figure out how forms with the same name may conflict across departments
  - This could be mitigated via other routes (e.g. Storing the form under an organisation and putting that organisation in the URL also)
- The submission method is currently stored in the code of the runner, we could add another "API" submission method as a default and create 
  a new submissions API

## Initial recommendation going forward (Dan)

The XGov designer/runner are probably a fine base to get things in place during private beta - although (as things move forward) we're likely to replace at least one of them with our own from scratch as the users of our service differ, it can get us in good stead for private beta where we can support our users more if required. 

The main outstanding question would be the one of 

The initial steps I would take:
- Add an API persistence option to the designer
  - NB: We can contribute this back upstream
- Add an API storage option for the Runner
  - NB: We can contribute this back upstream
- 

----

Dan's looked at it with a view to adding accounts/auth.
- xgov forms is just an editor for json forms, which you then give to the runner
- Does have a persistant layer (uses runner and s3 as persistance)
- blob store doesn't work
- we could use this as an editor, setting the persistance layer as an authenticated jwt layer
- bounce the management of the auth to a separate service 
- discussion: should we use this? It's react, and maybe not accessible.
	- Keyboard navigation with tab is not possible
- Could we change it? Maybe starting from scratch is better
- Maybe we could plug in this as the forms designer for Alpha, rewrite it in the future
- Publishing and preview could be done outside, as an api, keep it out of this builder

When you open a form in the form builder, it COPIES it?!