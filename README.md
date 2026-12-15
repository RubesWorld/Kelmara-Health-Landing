# Kelmara Health landing page

Marketing site for Kelmara Health and Vela, the bilingual (EN/ES) speech practice companion for people with aphasia after a stroke. The home page is written for outpatient speech therapy clinics.

- `index.html` is the whole site (inline CSS and JS, Google Fonts). Open it in a browser or serve it from any static host.
- The hero is a live 3D scene: a tablet on a turning plinth, with an IV stand and a heart monitor behind it. Its code is the last script in `index.html`, and its settings are the `CFG` object at the top of that script. It loads three.js 0.187.0 from jsDelivr. Where WebGL 2 is missing, or that load fails, the page shows the illustrated scene instead. On a slow device the scene drops its effects before any resolution, and becomes a still picture rather than run under 24 frames a second. To see what it is doing on a device, add `#stats` to the address or tap "Drag to turn" five times: a small readout shows the resolution, the frame time and each step taken.
- `thumb.png` is the link preview image (1200 x 630) named in the page's Open Graph tags. Its address points at `kelmara-health-landing.vercel.app`, so change it if the site moves to another domain.
- Language toggle: text carries `data-t` keys. English is in the markup and Spanish strings live in the `ES` dictionary in the script, so every string needs both.

## Open items
- The pilot request form is not wired to an endpoint yet. It validates, says on the page that it is a preview, and sends nothing.
- The founder letter quote is a draft and needs Ruben's edit before launch.
