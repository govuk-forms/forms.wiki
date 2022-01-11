https://github.com/XGovFormBuilder/digital-form-builder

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