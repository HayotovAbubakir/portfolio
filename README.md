# Portfolio

Personal site of Abubakir Hayotov, frontend developer.

One static page. The hero is a live 3D architectural model built with Three.js; the three blue buildings link to the case studies below it. Motion runs on GSAP and ScrollTrigger.

- Light and dark themes. At night the model's windows light up.
- English, Uzbek and Russian, switched in place.
- Respects `prefers-reduced-motion`.

No build step. Open `index.html`, or serve the folder:

```
python -m http.server 8765
```

Deployed to portfolio.kamolproject.com by Cloudflare Workers Builds: every push to `main` runs `npx wrangler deploy`.
