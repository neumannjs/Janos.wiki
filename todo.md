# To-dos

- [ ] Mention Janos on http://gitter.im/metalsmith to get more feedback
- [x] Github Bug? If you commit right before switching branches, and you switch back (fast) to the old branch, the old branch now returns the state from before the commit. Probably Github didn't parse the commit yet? Not sure how to fix this, also not 100% sure that it is because of a local caching issue.
- [ ] Add (API) documentation <http://documentation.js.org/> <https://www.hongkiat.com/blog/source-code-comment-styling-tips/> <https://github.com/lightningnetwork/lnd/blob/master/docs/code_contribution_guidelines.md>
- [ ] Add properties to tags (with md files?) like description, feature_image, etc.
- [ ] Create a plugin for related posts (based on tags, where author can be a tag as well using a separate metadataKey, maybe even mix it with posts from other (Janos) sites based on rss)
- [ ] Create a standard for (yaml) properties of the site metadata, posts, tags, nav (see the todo 'Add properties to tags')
- [ ] Create initial values for metalsmith.json metadata and other properties after creating a new repo
- [ ] Create Metalsmith plugin for calculating reading time
- [ ] Extract templates and components (now all logic is in the default template)
- [ ] Find a trick to preview staging builds.
- [ ] Fix different tags object in post vs metadata
- [x] Fix propagating of clicks on mobile, to prevent navigation bar from closing
- [ ] I10N
- [x] Improve UI branching workflow.
- [ ] Make PR for nuxt/auth oauth2.js `normalizePath(this.$auth.ctx.route.matched[0].path)`
- [ ] Set up proper testing (unit, integration, etc.) See this tip on integrating with debug <https://glebbahmutov.com/blog/good-logging/>
- [ ] Setup CI (only thing to do still is the Github action that copies the files from the Webpack build to the Janos repo)
- [ ] Show status of Github Page build
- [ ] Switch to <https://github.com/alexnewmannn/metalsmith-inline-source> This is a wrapper for <https://github.com/popeindustries/inline-source> which supports alternative fs implementations.
- [ ] Themes: ~~<https://github.com/bironthemes/biron-ghost-theme> and <https://github.com/nielsenramon/chalk> and~~ <https://github.com/spacenomads/Asteroids>
- [ ] Use discover-helpers <https://github.com/timdp/metalsmith-discover-helpers> and discover-partials <https://github.com/timdp/metalsmith-discover-partials> for registering. Find/create something similar for nunjucks filters. (The getSource loader should probably be a replace function, like how the partials are currently handled)
- [ ] Use the IF plugin <https://github.com/deltamualpha/metalsmith-if> instead of the using the dev-property in the metalsmith store.
- [x] Full file path in tooltip for files on hove in treeview repository explorer
- [ ] Explore [usage of web workers](https://braincoke.fr/blog/2020/03/use-web-workers-with-vue/#vue-code)
- [ ] (optional) <https://github.com/arccoza/metalsmith-favicons>
- [ ] (optional) A simpler interface with a WYSIWYG markdown editor (maybe: <https://nhn.github.io/tui.editor/latest/tutorial-example02-editor-with-horizontal-preview)>
- [ ] (optional) Check if this plugin offers better features than the current rootpath detection <https://github.com/radiovisual/metalsmith-rootpath>
- [ ] (optional) Create a tags (or topics) page with an overview of all the tags.
- [ ] (optional) Liquid (Jekyll templating language) support? <https://github.com/jstransformers/jstransformer-liquid>
- [ ] (optional) Make relative links work inside preview
- [ ] (optional) Only keep changed files local, proxy unchanged files directly from repository on Github
- [ ] (optional) Open previews on mobile full screen
- [ ] (optional) Switch to <https://github.com/isomorphic-git/lightning-fs>
- [ ] (optional) Update client on release of new version
- [ ] (optional) Use Lunr <https://github.com/CMClay/metalsmith-lunr>
- [ ] (optional) Switch to TypeScript <https://blog.logrocket.com/how-to-set-up-and-code-nuxt-js-apps-fully-in-typescript/>
- [ ] (optional) Use a Github App, instead of githubProxy. (inspired by utterances) <https://docs.github.com/en/free-pro-team@latest/developers/apps/identifying-and-authorizing-users-for-github-apps>
- [x] <https://medium.com/@gogl.alex/how-to-properly-set-up-eslint-with-prettier-for-vue-or-nuxt-in-vscode-e42532099a9c>
- [x] <https://vuejsdevelopers.com/2019/05/20/7-nuxt-tips-revisited/>
- [x] After running a dev MS build and then a prod MS build, the commit fails with mismatching SHA's. Fix this.
- [x] Choose template from template repository
- [x] Clean up code editor
- [x] Configure metalsmith
- [x] Finish Biron theme: Tag pages, images (in a new assets folder under \_src?), navigation for "virtual" pages like Home and Archive, Normal page.
- [x] Fix interface below mobile breakpoint
- [x] Fix replacement of /nuxt in build
- [x] Integrate GitHub flow (create tree, commit and push) with nice interface
- [x] Interface for creating first Janos repo (or direct to existent repo) via the oAuth flow
- [x] Interface for switching between Janos repos and create new ones. (via the access code flow)
- [x] Live update of preview
- [x] Logging <https://github.com/webcore-it/nuxt-log> (UPDATE: Used debug instead)
- [x] Look at <https://codesandbox.io/> it has an interesting interface
- [x] Make it possible to upload assets (images)
- [x] (optional) paste screengrabs
- [x] Make open files stateful (with a vuex store) and linked to fileContents
- [x] Preview (with base64 encoded images and inline JavaScript and CSS)
- [x] Setup proper debugging <https://medium.com/js-dojo/debugging-nuxt-js-with-vs-code-60a1a9e75cf6> and <https://medium.com/@robertoandres24/it-was-necessary-to-add-this-96a5a1501a78>
- [x] Use a branching workflow. Source, development, and staging branch. The source-branch only holds the source files (posts, \_layouts, ). The staging-branch is where the Metalsmith dev builds are stored. The staging-branch is where the Metalsmith productions builds are stored. Publishing is merging of the latest staging build into the master branch. The master branch holds the Jonas client, but you never see those files, because you never see the master branch in the client.

## Todo's Miksa template

- [x] Underlining headers thinner
- [x] Paging on the homepage
- [x] Footer
- [ ] Blockquotes styling
- [x] Code styling with highlight.js
- [ ] buttons and form styling
- [ ] Table styling
- [ ] Enlarge images on click <https://www.w3docs.com/snippets/html/how-to-add-an-onclick-effect-in-css.html> <https://web.dev/browser-level-image-lazy-loading/>
- [x] Image captions
- [ ] Video embeds (see biron theme)
- [x] Math
- [ ] Comments via github with https://utteranc.es/
- [ ] Featured articles
- [ ] Copy link to clipboard, with location, note and/or highlight (see: https://wicg.github.io/scroll-to-text-fragment/)
- [ ] Time to read post indicator
- [ ] 404 page
- [ ] Retina support https://imulus.github.io/retinajs/
- [ ] Emoji support
- [ ] Build MathJax with Webpack (<https://docs.mathjax.org/en/latest/web/webpack.html>). Use a boolean property in posts to load MathJax.
- [ ] Related posts
- [ ] (optional) Turbolinks <https://github.com/turbolinks/turbolinks>
- [ ] (optional) Webmentions <https://mxb.dev/blog/using-webmentions-on-static-sites/> (the client-side rendering part)
- [ ] Blogroll
- [ ] Webring
- [ ] Privacy disclaimer
- [ ] CC Share Alike license
- [ ] Update and Old post notices (when you've updated an old article to contain newly found information) based on a list of update dates and/or commits in the article frontmatter
- [ ] Switch to a minimalist css framework, either <https://milligram.io/> or <http://getskeleton.com/> (See if we can get into the [512kb club](https://512kb.club/))
- [ ] https://github.com/kaliber5/ember-responsive-image


## Full metalsmith run

- Notes get pushed to master branch
- Run metalsmith to publish the notes on the website
- Wait for Github Pages build to finish
- Send webmentions (using telegraph?) to brid.gy for new posts
- Receive syndication links back from brid.gy
- Add links to posts in markdown on master banch
- Rerun metalsmith to publish notes with syndications links

Downsides: This requires *a lot* of running metalsmith (which is slow and requires the interaction of Janos after using Quill or Monocle)

- Notes get pushed to master branch as markdown AND html using ultra simple html templates (using the same nunjucks template)
- Wait for Github Pages build to finish
- Send webmentions (using telegraph?) to brid.gy for new posts
- Receive syndication links back from brid.gy
- Add links to posts in markdown on master branch
- Run metalsmith to publish notes and update feeds. (Up until then the note was only reachable by permalink, no feeds contained a reference to it). Maybe it is possible to use <https://docs.microsoft.com/en-us/azure/azure-relay/relay-hybrid-connections-protocol> to trigger a metalsmith build.

A normal Metalsmith run only needs to create the html templates.

Downsides: Older posts don't get updated if the template changes.

## Indieweb todos

Inideweb has to many separate moving parts. The goal is to setup an Indie website in 10 minutes with Janos. So that is:

- IndieAuth
- Micropub
- Microsub
- Webmentions

Also we want to offload as much as possible to client side. The current implementation (as of 2021-04-16) depends too much on our Azure functions.

IndieAuth works ok right now.
We use [aperture](https://aperture.p3k.io/) for our Microsub server
Micropub is implemented using Azure functions exclusively.
Receiving webmentions is handled by webmention.io
Brid.gy handles the backfeeding of interactions from silo's to our webmention endpoint, and does the POSSE *to* silo's
We have been using monocle as the microsub client, but *alltogethernow.io* seems a better option. But in the end we want all those services to be provided by Janos.
[Micropublish](https://micropublish.net/) is a great micropub client. I prefer it to [Quill](https://quill.p3k.io/) becasue it supports syndication of Likes and reposts. (Alltogethernow.io does also support syndication of likes and reposts, but sometimes you want to repost a tweet that you didn't find in your Aperture feeds.)

- [ ] Port alltogether microsub client to Vue <https://github.com/alltogethernow/web>
- [ ] Offload Micropub to Janos microsub client (the alltogether port). So *if* you are in Janos already, we can do without all the Azure function stuff and just update the repo directly. (share the same library between azure functions and the client)
- [ ] Don't use Brid.gy anymore for publishing. Authenticate Twitter, Github (already done), Mastodon (and Strava?) to do all the publishing directly from the Janos client (or from the Azure function with the twitter access tokens in the jwt?)
- [ ] Port alltogether microsub server <https://github.com/alltogethernow/server> to clientside with data synchronisation to Github. Maybe use a javascript database? <https://pouchdb.com/>. Or create a microsub server from scratch: <https://indieweb.org/Microsub-spec>
- [ ] Send webmentions after publishing a post. (Currently not implemented, could start doing so with using <https://telegraph.p3k.io/>)
- [ ] (less important) Built alternatives for webmention.io and brid.gy (back-feeding), although I feel those services are quite ok. It would be nice to sign up automatically, so that a new Janos user doesn't need to interact with them. (Or better, host them myself and integrate with Janos authentication.)

## SEO

- [ ] https://github.com/garmeeh/next-seo
- [ ] https://github.com/seopanel/Seo-Panel
- [ ] https://developers.google.com/search/docs/beginner/intro-indexing

