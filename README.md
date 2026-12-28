# todo list

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```
### Compiles and minifies for production
```
npm run build
```
### Live demo
[https://lia5-todo-vue3.netlify.app/](https://lia5-todo-vue3.netlify.app/)
## What’s done:
- built with Vue 3;
- added 3 translations with i18n (not in the requirements, but it’s used everywhere) + a language switcher;
- translations use pluralization to handle different word endings in Russian and Ukrainian;
- set up SCSS styles (vue.config.js);
- added SweetAlert2 (for delete confirmation);
- a task can also be added to the list by pressing Enter;
- clicking “Cancel” clears the input if something was typed in it;
- collapsible panel for the completed tasks list;
- SVGs are inserted via a sprite (and one SVG is used as a background);
- added some hover states (although they’re not in the mockup), e.g. on the delete cross and on completed tasks;
- added the ability to move a completed task back to the to-do list (just by clicking it);
- the card list and the completed tasks list are hidden initially if there are no pending or completed cards.

## UPD:
- removed unnecessary comments;
- removed an unused component;
- changes to the Lang component (language switcher):
  * removed links from the language switcher (radio buttons are used instead);
  * the list is rendered with v-for;
  * the selected radio button value is tracked with v-model. The language is switched with @change;
- moved AddTask into a separate component; the value is passed from the child component to the parent (using mitt: emitter);
- moved the completed and pending task lists into two separate components; created custom events (emitter.emit) that pass data, and listeners for them (emitter.on);
- reworked the initial hiding of the card list and completed tasks list: styles (classes) are used instead of v-if, since the parent component tracks changes coming from the child components;
- fixed showing and hiding of the add task component: now done with :class instead of vanilla JS;
- added required-field validation for the text input, with an error message.


<!-- 
### Lints and fixes files
```
npm run lint
``` -->

<!-- ### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/). -->
