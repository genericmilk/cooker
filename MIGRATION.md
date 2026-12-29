# Migrating from Cooker to Laravel Vite

Cooker is winding down. Maintenance ends 30 days after version 10.0.1 is published. Existing releases will remain available, but pinning a release will not provide future security updates. Vite is Laravel's supported asset build setup; unlike Cooker, it needs Node and a package manager on machines that build assets.

1. **List the assets Cooker builds.** In `config/cooker.php`, map each recipe to its source file. Use the source files, not names such as `app.js` in the built output. Transfer the direct dependencies from `.cooker/cooker.json` into your `package.json`; check your imports and commit the new package-manager lockfile.
2. **Set up Vite.** Follow [Laravel's Vite guide](https://laravel.com/php/docs/master/vite) for your Laravel version. Keep an existing `vite.config.js` if you have one. A basic setup with separate CSS and JS entry points looks like this:

   ```js
   import { defineConfig } from 'vite';
   import laravel from 'laravel-vite-plugin';

   export default defineConfig({
       plugins: [
           laravel({
               input: ['resources/css/app.css', 'resources/js/app.js'],
               refresh: true,
           }),
       ],
   });
   ```

   Use your actual `.jsx`, `.tsx`, or `.ts` entry path where applicable. Configure the React or Vue plugin as needed. For React, follow Laravel's instruction to put `@viteReactRefresh` before `@vite`. If you use Tailwind 4, follow [Tailwind's Vite setup](https://tailwindcss.com/docs/installation/using-vite). Install Sass or Less if your entries use it and check your existing aliases and imports.

3. **Switch your Blade templates and build scripts.** Replace the corresponding `@cooker` calls with `@vite(['resources/css/app.css', 'resources/js/app.js'])`. If the JavaScript entry already imports the CSS, list only the JS entry. Use `npm run dev` locally and `npm ci && npm run build` in CI, assuming you use npm and have the standard Vite scripts. Update any deployment scripts that still invoke Cooker. Don't run both builders against the same `public/build` directory.
4. **Test the production build before removing Cooker.** On staging, load pages with JavaScript, styles and lazy-loaded chunks, and verify that the deployment includes Vite's manifest and hashed assets. Keep your previous deployment available for rollback. After Vite works, run `composer remove genericmilk/cooker` and remove unused Cooker configs, commands and workspace files. Keep your application source under `resources/`; it isn't Cooker cleanup.
