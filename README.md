# One Wheel Up

A side-view arcade wheelie game with three original 3D meshes. During a ride, throttle raises the front wheel and light brake taps lower it without killing momentum. Use the 3D garage to orbit the selected bike and Rig view to see its suspension joints.

## Controls

Up / W / Space: throttle. Down / S: brake. Left / A: lean back. Right / D: lean forward. R: restart. G: toggle the garage. On touch screens, hold the labelled controls. In the garage, drag or press the left and right arrows to orbit.

## Play or deploy

Open index.html in a browser, or run npm run build to produce dist/index.html. Cloudflare Workers uses npm run build and npx wrangler deploy.

The e-bikes use a telescoping fork and a rear swingarm with a constrained dogbone and bell crank. The Copperline hardtail has front suspension only. The strip includes gentle ripples for suspension testing.
