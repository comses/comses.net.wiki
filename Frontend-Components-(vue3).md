> **Note** 
>
> Development/migration from Vue 2 is ongoing in the [`vue3`](https://github.com/comses/comses.net/tree/vue3) branch

## Setup Overview

CoMSES Net uses [Vue JS](https://vuejs.org/guide) for adding interactive components that require javascript to the otherwise traditional web application built with Django. The components mostly revolve around forms or displaying interactive content. The [Vue Composition API](https://vuejs.org/api/composition-api-setup.html) is used for all of the Single-File Components (SFCs) as well as [composables](https://vuejs.org/guide/reusability/composables.html) for encapsulating reusable functionality.

### Frontend Service

[Vite](https://vitejs.dev/guide/) is used inside a docker container (part of docker compose setup) for development and build tooling. In development mode, vite runs a hot module replacement (HMR) server which uses ES modules in the browser to skip a build step enabling allowing for much quicker hot-reloading. In production, the code is built/bundled with Rollup into static files to be collected by the backend.

### Integration with the Backend

Typically, apps built with frameworks like Vue, React, etc. are Single-Page Applications that only have one entry point. Since we are embedding components in different pages, our components are each a small Vue application. These 'micro-apps' or entry points are all defined in the `apps/` directory and are then integrated with the backend by including them as Javascript assets and in the Django application's templates. [Django-vite](https://github.com/MrBin99/django-vite) is used to configure this integration.

For passing data back and forth, API endpoints on the backend are created with [Django REST Framework](https://www.django-rest-framework.org/). Additionally, HTML [data attributes](https://developer.mozilla.org/en-US/docs/Learn/HTML/Howto/Use_data_attributes) are sometimes used for passing data down to the component without an extra request.

## Form Management

Since the majority of components are forms, a lightweight form management library, [vorms](https://vorms.mini-ghost.dev/guide/), is used to manage reactive state and abstract away some of the uglier parts of [v-model binding](https://vuejs.org/guide/essentials/forms.html) that arise when working with more complex forms.

### `useField`

A wrapper for [`@vorms/useField`](https://vorms.mini-ghost.dev/api/use-field.html) that is used by individual form field components and registers the model value for the field with the property in the form context and returns the reactive state of the field.

### `useForm`

A wrapper for [`@vorms/useForm`](https://vorms.mini-ghost.dev/api/use-form.html) that creates a form context and returns handler callbacks and reactive state for the entire form. Additionally, it handles validation by taking in a [yup](https://github.com/jquense/yup) schema.

### Form Components

A small library of reusable form input components are defined in `components/form/`. These can be used outside of a form context, but are intended to be used in conjunction with `useForm` and already register the field with `useField` in the setup function. To be used in a form context, the `name` prop should be given to match the field property name given to `useForm`.

## Requests API

### `useAxios`

Creates an [Axios](https://axios-http.com/docs/intro) instance and returns the instance, state of the request, and functions for making requests that optionally take in success/error handler callbacks.

### API Composables

The rest of the requests API is comprised of individual composables that encapsulate request methods for a certain page or model (`useProfileAPI`, `useCodebaseAPI`, etc.). Each of these return reactive state of the request and functions for making requests.
