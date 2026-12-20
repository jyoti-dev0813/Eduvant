# EduVanta University

An immersive university site built with Next.js, React Three Fiber, custom GLSL, GSAP and a restrained interface.

## Run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm run lint
npm run build
```

## Notes

Cinematic scroll is driven by GSAP ScrollTrigger and Lenis. Theatre.js was left out: it is an animation-authoring studio, and adding it would not change the runtime sequences already described in code.

The campus is procedural geometry with a shared building list, so a glTF or GLB file can replace `Building` in `scenes/campus/CampusWorld.tsx` without changing the panel or the markers.

Contact and enquiry forms post to real route handlers. Messages are validated and kept in server memory for the life of the process, and the page returns a reference.

EduVanta and Auralis Bay are fictional. The phone number is an Ofcom drama reservation. Photography is from Unsplash.
