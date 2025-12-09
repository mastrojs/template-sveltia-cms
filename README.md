# Mastro Template Sveltia CMS

This is a TypeScript template for [Mastro](https://mastrojs.github.io)
when using [Deno](https://deno.com/) with the git-based [Sveltia CMS](https://github.com/sveltia/sveltia-cms) ([alpha docs](https://sveltia-cms-site.pages.dev/)).

To start, click the green button **Use this template** on the top right, select **Create a new repository** and choose a name for your project. (To deploy to GitHub Pages for free, your repo needs to be public.)


## Deploy

Finally, you'll also want to [Publish your website to GitHub Pages](https://mastrojs.github.io/guide/publish-website/) or another [static site host](https://mastrojs.github.io/guide/deploy/#deploy-static-site-with-ci%2Fcd).

Change the `backend` -> `repo` field in [`config.yml`](routes/admin/config.yml) to your actual `my-user/my-repo` (the values from `https://github.com/my-user/my-repo`).

### Deploy to a subdirectory (e.g. GitHub Pages)

If your site is at a URL like `https://my-user.github.io/my-repo` you'll want to adjust the [`config.yml`](routes/admin/config.yml) to:

```yaml
public_folder: /my-repo/media
```

where `my-repo` is your actual repository name.


## Run locally

    deno task start

and open <http://localhost:8000> and/or <http://localhost:8000/admin/> in your browser, or see
[install instructions](https://mastrojs.github.io/guide/cli-install/#setup-local-development-server).

To generate the whole static site (this will create a `generated` folder):

    deno task generate

This template uses [Deno](https://deno.com/) (which is recommended), but you can also use Node.js or Bun: replace the `deno.json` with a `package.json`, and adjust the `server.ts` as seen in the [Node.js template](https://github.com/mastrojs/template-basic-node) or [Bun template](https://github.com/mastrojs/template-basic-bun) respectively.


## 🚀 Next steps

To learn more about Mastro and building websites,
[follow the guide](https://mastrojs.github.io/guide/).

For a condensed overview of the Mastro web framework and static site generator, consult the [Mastro Docs](https://mastrojs.github.io/docs/).

To make sure you're using the latest Mastro packages:

    deno update --latest "@mastrojs/*"
