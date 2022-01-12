Hi friends, I just asked this in the Infrastructure Weekly meeting, but I'll open it up to everyone:We (in [#collect-information-from-users](https://gds.slack.com/archives/C01F4NWT6CW)) are considering what future authentication options [gov.uk](http://gov.uk) publishers would use to set up and retrieve data using our Hypothetical Form Builder. Google auth is just for GDS, PAAS auth is just for paas - **what method or methods would be best for us to support?** (edited) 

50 replies

---

[Philip Potter](https://app.slack.com/team/UADER7GQ4)  [1 day ago](https://gds.slack.com/archives/CACV4GHCL/p1641917315022300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

the "users" here are service team users, correct?

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [1 day ago](https://gds.slack.com/archives/CACV4GHCL/p1641917690022500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

publishers of content anywhere on govuk, ie, many different gov departments

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [1 day ago](https://gds.slack.com/archives/CACV4GHCL/p1641917728022700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Screenshot from 2022-01-11 16-15-11.png 

[

![Screenshot from 2022-01-11 16-15-11.png](https://files.slack.com/files-tmb/T8GT9416G-F02TXBRJXRP-0c237e6a7a/screenshot_from_2022-01-11_16-15-11_360.png)

](https://files.slack.com/files-pri/T8GT9416G-F02TXBRJXRP/screenshot_from_2022-01-11_16-15-11.png)

[](https://files.slack.com/files-pri/T8GT9416G-F02TXBRJXRP/download/screenshot_from_2022-01-11_16-15-11.png)

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [1 day ago](https://gds.slack.com/archives/CACV4GHCL/p1641917730023100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

these people, I think?

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [1 day ago](https://gds.slack.com/archives/CACV4GHCL/p1641917748023300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

if they could self-serve forms, what auth would be best to use (edited) 

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920360023600?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Sounds similar to the PaaS team's investigation into authentication a while ago.The conclusion back then was if you support single sign on from Google and Microsoft, you will have covered the majority of departmental users. And your users don't have to worry so much about offboarding, because they're using their corporate identities.

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920427023800?thread_ts=1641915429.022000&cid=CACV4GHCL)  

If you're looking at people who already publish content to [GOV.UK](http://GOV.UK) though, there's the signon app. Which is not without its flaws, but has the big advantage that people already have accounts.

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920818023900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

oh that's great thank you Rich

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920831024100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

we're currently scoping only to govuk

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920852024300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

I'm not familiar with the publishing setup, will all publishers certainly have signon creds?

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641920950024500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Always use GovUK Sign-in … Just sayin’ ![:wink:](https://a.slack-edge.com/production-standard-emoji-assets/13.0/google-medium/1f609@2x.png)

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641921155024700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

[@richard.towers](https://gds.slack.com/team/UAEH5J62J) what are the flaws we should be wary of?

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [23 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641922285024900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Everyone has to use MFA, and we only support TOTP. This annoys some users who can't use apps on phones.But all publishers who use Whitehall will have accounts already, so they won't blame _you_ for that.

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984335028300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

[@jamie.maynard](https://gds.slack.com/team/U01JQ4FKN8Y) do you have a link to sign-in docs, for implementation investigation? Is it oauth etc?

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984381028500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

[@alex.wilson](https://gds.slack.com/team/UK30ND47P) [@kerr.rainey](https://gds.slack.com/team/UAD9324E5) Are probably better people to ask ![:slightly_smiling_face:](https://a.slack-edge.com/production-standard-emoji-assets/13.0/google-medium/1f642@2x.png)

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984515028700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

I believe its OIDC under the hood but you’d need some sort of authorised user management as well… Or any citizen could use your service… but in principle we have the principle of “one login for government” maybe that should translate to services for Civil Servants as well just as a thought

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984658029000?thread_ts=1641915429.022000&cid=CACV4GHCL)  

also, I'm fuzzy about the difference between Sign-In and Sign-On

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984666029200?thread_ts=1641915429.022000&cid=CACV4GHCL)  

SO is for civil servants?

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984786029400?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Sign ***on*** is for civil servants who need to interact with [gov.uk](http://gov.uk) publishing.Sign ***in*** is the digital identity single sign on (![:try-not-to-cry:](https://emoji.slack-edge.com/T8GT9416G/try-not-to-cry/6c59157ff4ddf8f9.gif)) product for _everyone_ (I think) who needs to authenticate to a service. It's also the newer, shinier product.

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984822029700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

What Richard said ![:smile:](https://a.slack-edge.com/production-standard-emoji-assets/13.0/google-medium/1f604@2x.png)

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984845029900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

neat! Are we planning on using sign-in for everything, eventually? with like an "admin" flag for civil servants?

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [6 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984898030100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

I don’t think its been thought of in those terms yet… Although I can’t see why it couldn’t be at some point

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984915030300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

who should I talk to about hat? (edited) 

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641984944030600?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Ultimately Sign-in provides an identity like any id federation its down to your system to determine what that Identity can do ![:thinking_face:](https://a.slack-edge.com/production-standard-emoji-assets/13.0/google-medium/1f914@2x.png)

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985015030800?thread_ts=1641915429.022000&cid=CACV4GHCL)  

There's no plan that I've heard of to use sign-in for [gov.uk](http://gov.uk) publishing (although I wouldn't necessarily object).The admin flag you talk about starts to stray from authentication into authorisation, which should probably be solved by a separate system.

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985077031100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Currently sign-on solves both authentication and authorisation (e.g. can this person update HMRC content? can they update the prime minister's page? etc.). But it doesn't do a great job of either, tbh.

[Philip Potter](https://app.slack.com/team/UADER7GQ4)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985141031300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

I understand we (plan to?) use [GOV.UK](http://GOV.UK) sign-in as the auth system for service teams to self-serve their stuff. I'm not that close to this area though so I'm a bit hazy on the details.

[Kerr Rainey](https://app.slack.com/team/UAD9324E5)![:crow:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fcrow%2F07ec3045cd1b5b96.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985163031500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

From a technical pov [GOV.UK](http://GOV.UK) Sign In can be used as a standard OIDC provider.

[Philip Potter](https://app.slack.com/team/UADER7GQ4)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985171031700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

The product focus for DI is definitely end users and not service team users, but that doesn't mean that service team users couldn't use it

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985184031900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

be nice to unify everything though, right?

[Philip Potter](https://app.slack.com/team/UADER7GQ4)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985221032100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

yes, but priorities. DI already has a gazillion things to do

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985259032300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

oh of course, I wasn't imagining any extra work for DI

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985261032500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Similarly [GOV.UK](http://GOV.UK) - we've got a mostly working authentication solution right now, with limited benefit to replacing it. So expect the status quo to reign

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985262032700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

If the principle is one login for government then part of me thinks we should be able to consume those identities and use that… As I said… Authorisation is a separate system from ID

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985303032900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

currently I'm thinking we'll support multiple auth methods - hedge our bets on who "wins"

[Philip Potter](https://app.slack.com/team/UADER7GQ4)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985324033100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

**Authentication**. Authorisation is someone else's problem

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985342033300?thread_ts=1641915429.022000&cid=CACV4GHCL)  

But if you had an open source authorisation system which consumed [gov.uk](http://gov.uk) sign-on ids that would benefit all of gov of course

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985367033500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

ah apologies

[Tris Oaten](https://app.slack.com/team/UJVSVRTSP)![:rust:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Frust%2F0a258f031f42c456.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985372033700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

I'm indeed conflating these terms

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985410033900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

That said… in theory keycloak will already be able to consume those identities if they’re just standard oidc identities. (edited) 

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985527034200?thread_ts=1641915429.022000&cid=CACV4GHCL)  

One authentication feature that departments want is to use their corporate (gsuite / microsoft360) account to access services. That reduces the amount of creds their staff have to use, improves their ability to manage access centrally, and makes joiners / leavers processes simpler.I strongly doubt that DI will want to look at that aspect of authentication any time soon, because it doesn't make nearly as much sense for members of the public.It's possible (but unlikley) that sign-***on*** might be interested in adding that feature though.

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985612034400?thread_ts=1641915429.022000&cid=CACV4GHCL)  

But DI is just another identity provider like Google work spaces and Microsoft AD… If you fill in the authorisation piece of the puzzle for one you solve it for all three

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985695034600?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Yeah, I think we agree that authorisation is a problem to be solved separately

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985839034800?thread_ts=1641915429.022000&cid=CACV4GHCL)  

[@kerr.rainey](https://gds.slack.com/team/UAD9324E5) Does the ID provided by [gov.uk](http://gov.uk) sign-on provide an e-mail address with in it?

[Kerr Rainey](https://app.slack.com/team/UAD9324E5)![:crow:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fcrow%2F07ec3045cd1b5b96.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985864035000?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Yes.

[Richard Towers](https://app.slack.com/team/UAEH5J62J)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985864035100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

FWIW - [GOV.UK](http://GOV.UK) Publishing are thinking a bit about improving our authorisation situation. At the moment we have to write a lot of code to model who-has-access-to-what. We think we can probably do better.Eventually [#collect-information-from-users](https://gds.slack.com/archives/C01F4NWT6CW) will run into the same authorisation problems we have. Might be worth a conversation there so we don't solve the same problem twice.

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985872035500?thread_ts=1641915429.022000&cid=CACV4GHCL)  

Awesome! ![:smile:](https://a.slack-edge.com/production-standard-emoji-assets/13.0/google-medium/1f604@2x.png)

[Kerr Rainey](https://app.slack.com/team/UAD9324E5)![:crow:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fcrow%2F07ec3045cd1b5b96.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641985976035700?thread_ts=1641915429.022000&cid=CACV4GHCL)  

But you can't revoke that account. Once it is set up, it's just the "username". There is no ongoing verification that the user still has access to that email.

[Jamie Maynard](https://app.slack.com/team/U01JQ4FKN8Y)![:blob_cozy:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fblob_cozy%2Ffaa650114e9ea063.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641986030035900?thread_ts=1641915429.022000&cid=CACV4GHCL)  

No so good… oh do we provide the ability to change e-mail addresses on sign-on ids?

[Kerr Rainey](https://app.slack.com/team/UAD9324E5)![:crow:](https://slack-imgs.com/?c=1&o1=gu&url=https%3A%2F%2Femoji.slack-edge.com%2FT8GT9416G%2Fcrow%2F07ec3045cd1b5b96.png)  [5 hours ago](https://gds.slack.com/archives/CACV4GHCL/p1641986054036100?thread_ts=1641915429.022000&cid=CACV4GHCL)  

yes, or at least we will. (edited)