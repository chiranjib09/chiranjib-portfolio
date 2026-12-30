# Chiranjib Das — Portfolio

A fully 3D motion-graphics personal portfolio for Chiranjib Das, built with
plain HTML, CSS and JavaScript plus a custom Three.js scene. There is no
framework and no build step.

**Live site:** <https://chiranjib-portfolio-ashy.vercel.app>

Every push to `main` deploys to Vercel automatically.

## Run locally

```bash
node serve.cjs
```

Open <http://127.0.0.1:4322>. Stop the server with `Ctrl + C`.

## Structure

```
index.html            page structure
styles.css            layout, type and case-study gallery styles
main.js               navigation, project drawer and gallery content
scene.js              Three.js background scene
vendor/               local Three.js module
assets/work/          project covers and POHORCORE screenshots
serve.cjs             small zero-dependency local preview server
```

## Project visuals

- **POHORCORE Storefront** uses real screenshots of the live shop prototype.
- **Sattriya Dance Mudra Recognition**, **Zola Adventures Rides** and
  **Meter Registry System** use custom 3D cover visuals. Their gallery panels
  are coded concept interpretations of the projects, labelled as concepts.
