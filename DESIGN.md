# Realizo — design direction

Scope: presentation of the existing creative studio, not the generation, payment, authentication or wallet systems. Preserve existing navigation, routes, callbacks and user data.

## Direction
Reference: the supplied UMBRAL design video and the creator's guide to Motion, UI UX Pro Max, 21st.dev and frontend design. Borrow composition and interactions, never their brand or artwork. Realizo is a premium creative tool, not a generic AI landing page or a product shop.

## First viewport
- One full-bleed scene: layered atmosphere, oversized REALIZO wordmark behind a foreground product, fine editorial serif accent, restrained navigation.
- The foreground is a visual concept, not merchandise for sale. Prefer original, high-quality product photography with cutout and separate background layers. SVG concept illustrations are a temporary substitute; 2.5D tilt is not a 360-degree 3D model.
- Keep the create-video action immediately visible and a secondary templates action. No blocking splash screen, fake loading or marketing copy overload.
- Mobile: same hierarchy, readable title, controls inside viewport or naturally reachable by scroll. Never force a desktop composition onto a narrow screen.

## Motion
- Use Motion for React (framer-motion, already in the dependency lock) for spring-based pointer/touch tilt, product transitions, subtle scroll-linked depth and tactile buttons. CSS is appropriate for static layout and fallback.
- Gesture must respond visibly; swatches and arrows select the starting product concept, an existing UGC video example and an existing advertising-image example. Show them as independent examples, never claim they were generated from the same SKU. These actions use no credits.
- Scroll and touch must remain natural; avoid scroll hijacking. Honor prefers-reduced-motion, keyboard access and visible focus. Do not autoplay audio.
- Preserve video pause controls; play preview only when visible.

## Visual system
- Background #101414, warm neutral foreground #e9e1cf; restrained accent from product imagery. Keep contrast accessible.
- Bold clean sans-serif for brand and controls; editorial serif italic for occasional expressive copy. Generous whitespace, concise Spanish labels, no decorative card grids above the hero.
- Visual carousel for video, images, templates, free prompt and hyperreal PRO. The existing actions remain functional. Use authentic creative examples rather than generic icons.
- Use 21st.dev and other libraries as references after reviewing source, accessibility, dependencies and license. No new external services or secrets in production UI.

## Acceptance
Review desktop and mobile at 360, 390, 768 and 1440px, with touch and mouse, keyboard and reduced motion. Verify first viewport, title overlap, product selector, every CTA, video playback, existing login/navigation and generation entry. Run existing automated security and deployment checks. A GitHub commit is not evidence of a successful deployment or visual review.
