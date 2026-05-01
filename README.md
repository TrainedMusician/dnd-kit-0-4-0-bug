# DnD-kit v0.4.0 bug

Looks like you found my bug report repo! To reproduce the bug, follow these steps:

1. Run `npm install` to install all dependencies, including `v0.4.0` of DnD-kit/svelte
2. Run `npm run dev` and notice how the index page does not allow you to drop any items
3. Run `npm run build` and `npm run preview`, to start production mode. Navigate to the index page and notice the same behavior
4. Change the `@dnd-kit/svelte` and `@dnd-kit/helper` version to `v0.3.2`
5. Run `npm install` to install the downgraded dependencies
6. Run `npm run dev` and notice how the index page does allow you to drop any items now
7. Run `npm run build` and `npm run preview`, to start production mode. Navigate to the index page and notice the same behavior
