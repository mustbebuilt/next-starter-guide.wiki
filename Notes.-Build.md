## Develop vs Production

When developing our application we test it via:

```console
npm run dev
```

This is used while actively developing your application. It allows you to see your changes in real-time as you make them and supports 'hot-reloading'. Here the focus is on the developer experience.

When we are ready to view a 'production' site we use:

```console
npm run build
```

This command is used to create an optimized production build of your Next.js application. The output of the build will appear in the `.next` folder.

```console
npm run start
```

Related to build the `npm run start` command will start the Next.js server in production mode **after** it has been built with `npm run build`.

## Application Rendering

When a production application is build with `npm run build` the application is 'rendered'. By rendering we mean the process by which Next.js generates HTML and associated assets for your web pages. There are three types of rendering:

- Static Rendering
- Dynamic Rendering
- Streaming
- > [!NOTE]
  > With Next.js applications built with 'App Router' (the technique used throughout this tutorial) the rendering strategy is by default set for you.

### Static Rendering

Static rendering is where the build process creates all the necessary files at build time. These files are optimized for performance. However, if something changes the pages need to be re-build and re-published.

Static rendering is the default approach taken by Next.js and App Router.

### Dynamic Rendering

With Dynamic Rendering, routes are rendered for each user at request time.

Dynamic rendering is useful when a route has data that is personalized to the user or has information that can only be known at request time or search values.

### Render Table

When a build process is triggered with `npm run build` an output similar to below is generated:

```console
> my-app@0.1.0 build
> next build

  ▲ Next.js 14.2.5
  - Environments: .env.local

   Creating an optimized production build ...
 ✓ Compiled successfully
 ✓ Linting and checking validity of types
 ✓ Collecting page data
 ✓ Generating static pages (6/6)
 ✓ Collecting build traces
 ✓ Finalizing page optimization

Route (app)                              Size     First Load JS
┌ ○ /                                    145 B          87.1 kB
├ ○ /_not-found                          871 B          87.9 kB
└ ○ /films                               145 B          87.1 kB
+ First Load JS shared by all            87 kB
  ├ chunks/23-b75664ace61c0abb.js        31.5 kB
  ├ chunks/fd9d1056-2821b0f0cabcd8bd.js  53.6 kB
  └ other shared chunks (total)          1.84 kB


○  (Static)  prerendered as static content
```

The `○` indicates static rendered content, so in this example all the content is static.

The `ƒ` symbol indcates dynamic content server-rendered on demand.

The static site is build into `.next\server\app`. These static files could be hosted on a 'dumb' server such as a AWS S3.

Amongst the files will be recognizable `HTML` files but also `.rsc` files. The `.rsc` files are generated as part of the output when using the React Server Components (RSC) feature.

To run the site locally (as static) use the command `npm run start`.
