This is our current thinking on how we might handle versions in the GOV.UK Forms product. This originated as a spike in February 2022, but we intend to iterate it as we learn more.

We are fairly sure we will need a way to handle versions at some point but exactly what form this takes, and when we implement it, is a question we think is best answered during private beta. 

## No versioning

![The diagram starts at Draft.
Draft moves to Review via Submit for review
Review moves to Draft via Edit after review
Review moves to Live via Publish reviewed form
Live  moves to Unpublished via Manually unpublish
Unpublished moves to Draft via Edit form](https://lh3.googleusercontent.com/ma58Zz0PGUYlvK-h8YCl5B4Lxc0PgHwQQLdcHHeED7UN98gsjmjRCjtMg9DCIVSHibvQXKAAZHWjh1W2M1XM6Q8zTHCCVSfN3_EAZtxr6QGkRj9dOsdSXlMk7Rb2TdmvyUflBZNd "Flow diagram showing form states")

[View diagram - Mermaid Live Editor](https://mermaid.live/edit/#pako:eNpV0MuuwiAQBuBXmcyqJvoCXbiodKeJ8bJjM8rUkgBtEDTG-u5Si_EcVjPhm38CTzx3irHEi6e-hYOQDtKpCuGpCbPcwWKxhGEfT1YHaDoPnm-a7wOsit2nynA1wVollsb5B6t_YBtPRl_bfMtqzLQDiGKtb5yzxEQ35CIZ84Do-mlqgLo4fhtWmdd_Vk9pFc7RsrekVXrfc2QSQ8uWJZapVNxQNEGidK9EY68o8DjfeSwbMleeI8XQ7R_ujGXwkb9IaErfZbN6vQGP_WkM) 

This flow has no native way to update a form without unpublishing it. This would mean that updating a form would be tricky - have to make a new form, get the link on GOV.UK changed, then unpublish the old form. Clunky, but guarantees that the change goes through the GOV.UK publisher, so it introduces a degree of quality control. This implementation would make it easy to handle users who are filling out a form when the form changes (they’ll stay on the old form by default), but creates a few issues:

-   Old forms will hang around until they’re unpublished, which will require some manual management
    
-   No clear way to tell which forms on our platform are unique and which are multiples of the same form
    
-   More work for GOV.UK publishers

This is unlikely to be a long-term solution, but maybe this is enough for the initial release during private beta.

## Simpleish versioning

![The diagram starts at New Version.
New version moves to Draft
Draft moves to Review via 'Submit for review'
Review moves back to Draft via 'Edit after review'
Review moves to Live via 'Publish reviewed form'
Live moves to Unpublished via 'Manually unpublish'
Live moves to Unpublished via 'Publish another version'
Live moves back to New version via 'Edit form'
Unpublished moves back to New version via 'Edit form'](https://lh3.googleusercontent.com/EgpV2_QD78DuU4wUrTB6TUFZNDbiDH6mOKYWUKPmdsK5W5C6tAxWnhfiQB6YmkLz8QKgyTt4uS6WQVIUV3n5PIsQByk8jM2yesVcbSF2ixHpo9U66biR0wdJiUlZf6MUce6Qwokt)

[View diagram - Mermaid Live Editor](https://mermaid.live/edit#pako:eNplkU1ugzAQha8ymhWVkguwqBQCuzaqmmRVupjEQ7GEbWRsoijk7jUYVKF6NZ73vTf-eeDVCMYUfyy1NZzyUkNYu68D36Bn20mjv2G7fYUsyS1V7iUC2dQbjv6ipIPKWLDcS74NsE8-p2oG9xEsRMCCnf_AbAV8-Esju3pWWYyZaoA8eZM9z1l5RN9Je2qaO3jdRtcARXJeNizW-JJM2rg6zJ9vFTwrbDphHLqLQvFfwA0qtoqkCE_2GLESQ6jiEtNQCq7IN67EUj8D6ltBjke_sZhW1HS8QfLOHO_6iqmznhcolxR-QM3U8xceV4MW) 

Here we’ve added the concept of ‘versions’ within the platform. These are created when someone tries to edit a Live or Unpublished form. This would make it easier to roll back to previous versions of the form, or to abandon an unwanted draft. In this model we don’t bother creating versions when a draft or review form is edited, in order to reduce the number of simultaneous versions of the same form - we assume that a version is only worth taking a snapshot of when it goes live.  This model could work well with the comment-based reviewing in the publishing prototype - if we attach the comments at version level then we can avoid the situation where long-lived forms have years worth of comments, and make it easier to see what changes the comments apply to.

### Possible UI
A simple interface for managing versions might look something like this:
![](https://lh3.googleusercontent.com/EeJj5C7Y9J_Nnu-5XqiMe25rgSTy6MJ8iQfObgpllCtzFJPieRQVwabcTXeouOgRFdcwI-UcYOtgHAIYm_Mwi62glrk-epSgxD6fZaIYBaaCVIo5nCjRdx7lOiM3eAhj_iNv8J6D)
[Implemented in our publishing prototype](https://forms-prototypes.london.cloudapps.digital/publisher/versions)

Editing one of the older versions would create a new draft version, and make it the current item:  
![](https://lh4.googleusercontent.com/L2NkZO1lRYlgaT6lP4xu_AZwAcZ-o_nva1n4z73vt9fWrYa1bEzyUji-zJBDx4MJg7-TtMpSHEMR1u1j0SDYGqoEVuMX11z1E_uR9os5n4eK0-woAW6HL_JZBDTQMst44npXxLlT)

### Whitehall versioning features

Whitehall has a concept of versions (which they call ‘editions’). It seems to work similarly to the ‘simplish versioning’ flow detailed above. After a form has been published, users can create new versions.

It looks like only one draft edition can exist at a time - so once a draft edition has been created editors are expected to either edit it or discard it and start again. 

They do have a way to compare versions - this is a nice feature, and probably something we could do, but could easily get complicated when not using plaintext and markdown content.

‘Create new edition to edit’ button creates a new draft version of the item:
#### Screenshots![](https://lh3.googleusercontent.com/73eHT1gJTp8SeN7d51Hi9Tk_VXDwWJVi_7MUupBi7qFfa4KMm-ObNKWpyewjQ5evYrIDtS6hYDQHbNpEAJkUHVcRD9hx8aTXfj20fhK8CVPW_QGNOOz-Ifi-2_ow1IG1NWM-baqv)

Comments (‘remarks’ in Whitehall) are attached at version level:
![](https://lh6.googleusercontent.com/gJlASlwYsTxsIfk5Mmj-kZAOXZvRoGQ-qtQ_ROwKZUIEuR-r5nJrJEww6RZPMmYBouywiWWo_lPm5HACPR4rgE5uRmfAXvjmiCz2YPQ0lAo5D-7vcy-CE_owov7xsNmvm0mL6i6H)

Whitehall has a diff tool for comparing versions:
![](https://lh3.googleusercontent.com/QBBXQuaZW90vryQ8DjKvbZzmCjxBtYznmk45ylVVovCmA0eyFbQzTw_nXX1TncYOv3GJpN59HmIpip_Z3oUArz266r4_bc3ao2bVlq2MuH8S2ykpKQtBp15GV_9SMgUQM2o6mfaN)  

## Things to try in Private Beta and beyond
This document provides a broad overview of our possible approach to versions, but we intend to iron out the details in Private Beta with real users. Things we're interested in experimenting with include:
- Where is the right point in the form lifecycle to save a version? In the 'Simpleish' proposal we're assuming that it's when a document gets published, which feels like a reasonable starting point, but users may want it to happen at other times.
- Do we preserve the comments on older versions, or should these be considered temporary?
- How transparent should the versioning process be? Is it something users will want to be aware of when they're working on (as it is on Whitehall), or should it be something that happens in the background?
- What happens for an end user when a new version is published? Do they continue filling out the old version? Are they redirected to the beginning of the new form? Would we want to vary this depending on whether the change is minor?

There will be lots of interaction and content design concerns not thought of here.