# React Foundations - Composition

Your task is to create a rating component that **_closely_** resembles (looks as close as possible) to the one found under `/design` folder: `design/images/desktop.png`.

![rating-component](./design/images/desktop.png)

## Development environment

Make sure to clone this repo and run `pn dev` to compile your app and launch a development server using `vite`.

## Assets you might need

- Logo `SVG`

```html
<svg
  aria-labelledby="logo-title"
  width="80"
  height="80"
  viewBox="0 0 49 48"
  fill="none"
  xmlns="http://www.w3.org/2000/svg"
>
  <title id="logo-title">The logo of Annotates</title>
  <desc>
    By clicking on Annotates logo, you will be redirected to our homepage
  </desc>
  <path
    d="M24.5 12.75C24.5 18.9632 19.4632 24 13.25 24H2V12.75C2 6.53679 7.03679 1.5 13.25 1.5C19.4632 1.5 24.5 6.53679 24.5 12.75Z"
    fill="#17CF97"
  ></path>
  <path
    d="M24.5 35.25C24.5 29.0368 29.5368 24 35.75 24H47V35.25C47 41.4632 41.9632 46.5 35.75 46.5C29.5368 46.5 24.5 41.4632 24.5 35.25Z"
    fill="#17CF97"
  ></path>
  <path
    d="M2 35.25C2 41.4632 7.03679 46.5 13.25 46.5H24.5V35.25C24.5 29.0368 19.4632 24 13.25 24C7.03679 24 2 29.0368 2 35.25Z"
    fill="#17CF97"
  ></path>
  <path
    d="M47 12.75C47 6.53679 41.9632 1.5 35.75 1.5H24.5V12.75C24.5 18.9632 29.5368 24 35.75 24C41.9632 24 47 18.9632 47 12.75Z"
    fill="#17CF97"
  ></path>
</svg>
```

- Alert `SVG`

```html
<svg
  xmlns="http://www.w3.org/2000/svg"
  height="24px"
  viewBox="0 0 24 24"
  width="24px"
  fill="#F97816"
>
  <path d="M0 0h24v24H0z" fill="none" />
  <path
    d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm1 15h-2v-6h2v6zm0-8h-2V7h2v2z"
  />
</svg>
```

## CSS Background image

The `css` needed for the background is the following. It should take the full viewport height.

```css
padding: 2.5rem;
background: white;
height: 100%;
position: relative;
background-image:
  repeating-linear-gradient(
    22.5deg,
    transparent,
    transparent 2px,
    rgb(75 85 99 / 6%) 2px,
    rgb(75 85 99 / 6%) 3px,
    transparent 3px,
    transparent 8px
  ),
  repeating-linear-gradient(
    67.5deg,
    transparent,
    transparent 2px,
    rgb(107 114 128 / 5%) 2px,
    rgb(107 114 128 / 5%) 3px,
    transparent 3px,
    transparent 8px
  ),
  repeating-linear-gradient(
    112.5deg,
    transparent,
    transparent 2px,
    rgb(55 65 81 / 4%) 2px,
    rgb(55 65 81 / 4%) 3px,
    transparent 3px,
    transparent 8px
  ),
  repeating-linear-gradient(
    157.5deg,
    transparent,
    transparent 2px,
    rgb(31 41 55 / 3%) 2px,
    rgb(31 41 55 / 3%) 3px,
    transparent 3px,
    transparent 8px
  );
background-size: 40px 40px;
```

## Font

The app is using font `Montserrat`. You can easily find it in [Google Fonts](https://fonts.google.com/)

## Videos

Watch `design/videos` for a full breakdown on how your `notes` app should behave.

## Note Category

When a note category is entered, a corresponding alert color icon is rendered

```
low: green
medium: orange
high: red
```

> [!IMPORTANT]
> Think about accessibility! For visually impaired people, this might not make sense at all. Remember to author the page for ALL users.

## Keyboard Navigation

As shown in the video `design/videos/adding-note-flow.mp4`, you are able to easily use the keyboard to navigate between form elements. You can also open and close the `note-form`.

## Delete confirmation

As seen in the video `design/videos/delete-note.mp4`, the `popup` confirmation should be placed at the center of the screen.

- An user can click anywhere on the screen and `cancel` the confirmation.

- An user can press `<esc>` key to cancel the `popup`.

- An user can delete the note `only and only if` an user clicks on `delete` in confirmation popup.

## Components - UI Tree

At minimum, your app must be made of the following components (UI - Tree: [ui-tree](https://react.dev/learn/understanding-your-ui-as-a-tree)):

```html
<App />
<!-- prettier-ignore -->
<Header />
<!-- prettier-ignore -->
<Form />
<Notes />
```

## Linting

Make sure to setup `eslint` with `stylelint` to lint your project.

- Can you add some `linting` rules for `React`?
  - React `eslint` plugin: [official-docs](https://github.com/jsx-eslint/eslint-plugin-react)
  - React Hooks `eslint` plugin: [official-docs-hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks)
  - React Refresh `eslint` plugin: [react-refresh](https://www.npmjs.com/package/eslint-plugin-react-refresh)

## Git Branching

If you need a refresher on `Git Branching`. Check [this](https://www.theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors) out.

> [!IMPORTANT]
> This project requires you to setup `Git` and `GitHub`. Use what we have learned so far `Branching`, `Merging`, `Pulling`, and `Pushing`. Also, use `git merge <branch> --no-ff` to preserve branch history. When showcasing your project, you can also show your development branches.
