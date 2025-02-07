## [React](https://react.dev/)
<img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="50">

React is a popular SPA library which makes it possible to create a component based user interface.

## [Redux](https://redux.js.org/)
<img src="https://redux.js.org/img/redux.svg" width="50">

Redux introduces a global state management as an alternative to React's component based state management. Therefore the global state can be changed and selected from every component. This results in a more maintainable/easier to debug state for the application, especially for bigger projects.

#### [Redux Toolkit & Queries](https://redux-toolkit.js.org/rtk-query/overview)
Redux Toolkit is a set of tools to simplify the usage of Redux state development. It is often used in combination with RTK Query which allows the application to smartly cache data that was fetched from an API. The data from the response can then easily be fed to the applications Redux state.

## [Vite](https://vite.dev/)
<img src="https://vite.dev/logo.svg" width="50">

Vite is a modern build tool featuring hot module reloading that outperforms traditional bundlers. It offers a fast development server and build process.

## [React Router](https://reactrouter.com/en/main)
<img src="https://reactrouter.com/_brand/React%20Router%20Brand%20Assets/React%20Router%20Logo/Dark.svg" width="50">

The React Router package enables client side routing for React. By that the user can navigate through the application, changing the app URL and rendering different pages/components, without making a new request.

## [TailwindCSS](https://tailwindcss.com/)
<img src="https://tailwindcss.com/_next/static/media/tailwindcss-mark.3c5441fc7a190fb1800d4a5c7f07ba4b1345a9c8.svg" width="50">

Tailwind is often used in combination with postcss. It features a set of classes which can be applied to HTML elements and components to style them directly in the component file instead of relying on custom CSS files & classes.

## [Playwright](https://playwright.dev/)
<img src="https://playwright.dev/img/playwright-logo.svg" width="50">

Playwright is an E2E testing library for web applications which supports testing in most modern browsers. It also features a handy UI mode which makes it easier to debug automated tests.

## UI
#### [ShadCn UI](https://ui.shadcn.com/)
<img src="https://avatars.githubusercontent.com/u/139895814?s=200&v=4" width="40">

ShadCn is a kind of different approach to UI component libraries. It features a set of modern looking UI components which are highly customizable. The components are integrated into the project and can be adjusted to the projects. This results in a simple to use but still highly customizable component library. ShadCn is used with TailwindCSS.

#### [Lucide React](https://lucide.dev/guide/packages/lucide-react)
<img src="https://lucide.dev/logo.dark.svg" width="40">

Lucide is an icon pack library which features a set of customizable & easy to use icons.

## APIs

#### [Open-Meteo Weather API](https://open-meteo.com/en/docs)
This API was used in to get weather data based on provided longitude and latitude parameters. It features a lot of weather data attributes and a 16 day weather forecast while still being free for up to 10k API calls a day. Thank you!

#### [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api)
The Geocoding API by Open-Meteo was used to get city data by providing a city name as parameter. It provides information about the city, like longitude and latitude, which was then used to get weather data.