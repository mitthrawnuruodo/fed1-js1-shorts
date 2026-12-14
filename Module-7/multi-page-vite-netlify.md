# Only what is on the packing list

**Estimated time:** about 1.5 hours for the core path, plus 30 minutes for the self study task.  
**Prerequisites:** Modules 1 to 6, plus lesson 7.1. The extra lesson [Two jobs, two tools](typescript-with-vite.md) helps, since this one goes through the setup a little faster. You also need Git and a GitHub account, which you have used before.  

This is an optional extra lesson that takes a Vite project from lesson 7.1 a few steps further: a site with three pages in folders, a proper build, and a live version on the web that updates every time you push to GitHub.

Two sentences carry it:

**1. While you work, Vite finds any page you ask for, so a site with several pages seems to just work.**

**2. When you build, Vite only packs the pages on its list, and until you add the rest, that list has only one page on it.**

The running example is the website for a small, made-up pottery club. It has a home page, a page listing the classes, and a page inside the classes folder with the schedule for the kiln (the oven that bakes the clay).

---

## Part 1 - Tools and accounts

You need Node.js to run Vite. Open a terminal (in VS Code, **Terminal**, then **New Terminal**) and check that both of these print a version number:

```text
node -v
npm -v
```

The Node version should be 22.12 or higher. If either command is not found, or the version is older, go to `nodejs.org`, download the version marked **LTS**, and run the installer. (If you are on a Mac and already use Homebrew, `brew install node` works too.) Then close VS Code completely, open it again, and try once more.

<details>
<summary>On Windows: the error about running scripts</summary>

On many Windows computers, the first `npm` command in VS Code's terminal stops with a red error saying that `npm.ps1` cannot be loaded because running scripts is disabled on this system. Nothing is broken. It is a safety setting in Windows. Run this line once in the terminal, type `Y` if it asks you to confirm, and then open a new terminal:

```text
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

If you would rather not change the setting, switch the terminal to **Command Prompt** or **Git Bash** instead, using the small arrow next to the **+** at the top of the terminal panel. [Two jobs, two tools](typescript-with-vite.md) goes through both ways in more detail.

</details>

Finally, make a free account on `netlify.com`. The easiest way is to sign up with your GitHub account, since Netlify will need to talk to GitHub later anyway.

---

## Part 2 - The project

Open your `Repos` or `Projects` folder in VS Code (the one outside iCloud and OneDrive), open a new terminal, and run:

```text
npm create vite@latest pottery-club -- --template vanilla-ts
```

This is the same command as in lesson 7.1, with the answers to two of the questions written straight into it: the name `pottery-club` becomes the name of the project folder, and `vanilla-ts` means "plain TypeScript, no framework". At the time of writing, Vite still asks two questions. Answer **No** to "Add Vite DevTools?", and **No** to "Install with npm and start now?", since we want to tidy up a bit first.

Then choose **File**, then **Open Folder**, and open the new `pottery-club` folder. Open a new terminal, which now works inside `pottery-club`, and run:

```text
npm install
npm run dev
```

The terminal shows an address, usually `http://localhost:5173/`. Open it, and you see Vite's welcome page. It works, so stop the server for now: click in the terminal and press **Ctrl+C**.

### Clearing away the demo

Vite has put in a little demo that we do not need. Delete `src/main.ts`, `src/counter.ts`, the whole `src/assets` folder, and `public/icons.svg`. Keep `public/favicon.svg`, `src/style.css`, `index.html`, `package.json`, `tsconfig.json` and `.gitignore`. The exact demo files change a little between Vite versions, so if yours look slightly different, delete the demo files and keep the rest.

Anything in the `public` folder is copied to the finished site exactly as it is, which is why the favicon lives there.

### Three pages in three places

Here is the structure we are aiming for. Make the two new folders, `classes` and `classes/kiln`, yourself.

```text
pottery-club/
  index.html
  classes/
    index.html
  classes/kiln/
    index.html
  public/
    favicon.svg
  src/
    style.css
    data.ts
    footer.ts
    classes.ts
    kiln.ts
  package.json
  tsconfig.json
```

Each page is an `index.html` inside its own folder. That way the address of the classes page is `/classes/`, which looks tidy in the browser.

Replace everything in `index.html` with this:

File: `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <link rel="stylesheet" href="/src/style.css" />
    <title>Sunday Pottery Club</title>
  </head>
  <body>
    <nav>
      <a href="/">Home</a>
      <a href="/classes/">Classes</a>
      <a href="/classes/kiln/">Kiln schedule</a>
    </nav>
    <main>
      <h1>Sunday Pottery Club</h1>
      <p>Clay, tea and good company every Sunday afternoon.</p>
    </main>
    <footer></footer>
    <script type="module" src="/src/footer.ts"></script>
  </body>
</html>
```

The `<script>` tag points straight at a `.ts` file, which the browser could never run on its own. While you develop, Vite steps in and hands the browser plain JavaScript instead. And all the paths start with `/`, which means "from the top of the site". That makes them work the same on every page, however deep in the folders the page is.

The other two pages look almost the same. Make them in their folders:

File: `classes/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <link rel="stylesheet" href="/src/style.css" />
    <title>Classes - Sunday Pottery Club</title>
  </head>
  <body>
    <nav>
      <a href="/">Home</a>
      <a href="/classes/">Classes</a>
      <a href="/classes/kiln/">Kiln schedule</a>
    </nav>
    <main>
      <h1>Classes</h1>
      <ul id="class-list"></ul>
    </main>
    <footer></footer>
    <script type="module" src="/src/footer.ts"></script>
    <script type="module" src="/src/classes.ts"></script>
  </body>
</html>
```

File: `classes/kiln/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <link rel="stylesheet" href="/src/style.css" />
    <title>Kiln schedule - Sunday Pottery Club</title>
  </head>
  <body>
    <nav>
      <a href="/">Home</a>
      <a href="/classes/">Classes</a>
      <a href="/classes/kiln/">Kiln schedule</a>
    </nav>
    <main>
      <h1>Kiln schedule</h1>
      <ul id="firing-list"></ul>
    </main>
    <footer></footer>
    <script type="module" src="/src/footer.ts"></script>
    <script type="module" src="/src/kiln.ts"></script>
  </body>
</html>
```

### The style and the data

Replace everything in `src/style.css` with a few simple rules, so the pages are pleasant to look at:

File: `src/style.css`

```css
body {
  font-family: sans-serif;
  max-width: 40rem;
  margin: 0 auto;
  padding: 1rem;
  background-color: #f7f1ea;
  color: #3b2a20;
}

nav {
  display: flex;
  gap: 1rem;
}

footer {
  margin-top: 2rem;
  font-size: 0.9rem;
}
```

The data lives in one file, with an interface for each kind of thing, so both pages agree on what a class and a firing look like:

File: `src/data.ts`

```ts
/** One class that people can sign up for. */
export interface PotteryClass {
  title: string;
  teacher: string;
  spotsLeft: number;
}

/** One planned firing of the club kiln. */
export interface Firing {
  date: string;
  kind: 'bisque' | 'glaze';
}

export const classes: PotteryClass[] = [
  { title: 'Pinch pots for beginners', teacher: 'Mari', spotsLeft: 4 },
  { title: 'The wheel, first steps', teacher: 'Jon', spotsLeft: 0 },
  { title: 'Glazing without tears', teacher: 'Mari', spotsLeft: 2 },
];

export const firings: Firing[] = [
  { date: '2027-01-10', kind: 'bisque' },
  { date: '2027-01-24', kind: 'glaze' },
  { date: '2027-02-07', kind: 'bisque' },
];
```

The line `kind: 'bisque' | 'glaze'` means that the kind can only ever be one of those two exact words. (A bisque firing is the first bake of raw clay. A glaze firing is the second, which melts the glaze into glass.)

### The code for each page

Every page loads the footer file, so the footer is written in one place only:

File: `src/footer.ts`

```ts
/**
 * Writes the same footer text on every page that loads this file.
 */
function renderFooter(): void {
  const footer = document.querySelector('footer');

  if (!footer) {
    throw new Error('The page has no footer.');
  }

  const year = new Date().getFullYear();
  footer.textContent = `Sunday Pottery Club - ${year}`;
}

renderFooter();
```

TypeScript has never seen your HTML, so it cannot know whether there is a `footer` on the page. The `if` with `throw` is a check that runs: if the footer is missing, the code stops with a clear message, and below the `if`, TypeScript knows that `footer` is a real element. (If you have done [Check it, and TypeScript believes you](checking-what-typescript-cannot-see.md), you know this as a type guard.)

File: `src/classes.ts`

```ts
import { classes, type PotteryClass } from './data.ts';

/**
 * Builds the text for one class, including how many spots are left.
 * @param potteryClass The class to describe.
 * @returns A line like "Pinch pots for beginners with Mari (4 spots left)".
 */
function describeClass(potteryClass: PotteryClass): string {
  if (potteryClass.spotsLeft === 0) {
    return `${potteryClass.title} with ${potteryClass.teacher} (full)`;
  }
  return `${potteryClass.title} with ${potteryClass.teacher} (${potteryClass.spotsLeft} spots left)`;
}

/**
 * Draws every class as a list item inside #class-list.
 */
function renderClasses(): void {
  const list = document.querySelector<HTMLUListElement>('#class-list');

  if (!list) {
    throw new Error('The page has no #class-list list.');
  }

  for (const potteryClass of classes) {
    const item = document.createElement('li');
    item.textContent = describeClass(potteryClass);
    list.appendChild(item);
  }
}

renderClasses();
```

<details>
<summary>Why "type" in front of PotteryClass?</summary>

`classes` is a real value that exists while the page runs. `PotteryClass` is only a description for TypeScript, and it disappears completely when the code is turned into JavaScript. The settings Vite gave you in `tsconfig.json` ask you to mark such imports with `type`, so it is clear that nothing needs to be loaded for them. If you leave it out, the build stops with this error:

```text
error TS1484: 'PotteryClass' is a type and must be imported using a type-only import when 'verbatimModuleSyntax' is enabled.
```

You can write `type` in front of each name that is a type, as here, or put the types on their own line with `import type { PotteryClass } from './data.ts';`. Both do the same.

</details>

File: `src/kiln.ts`

```ts
import { firings } from './data.ts';

/**
 * Draws every planned firing as a list item inside #firing-list.
 */
function renderFirings(): void {
  const list = document.querySelector<HTMLUListElement>('#firing-list');

  if (!list) {
    throw new Error('The page has no #firing-list list.');
  }

  for (const firing of firings) {
    const item = document.createElement('li');
    item.textContent = `${firing.date}: ${firing.kind} firing`;
    list.appendChild(item);
  }
}

renderFirings();
```

---

## Part 3 - Everything works (or does it?)

Start the development server again with `npm run dev`, and click around. All three pages show up, with lists and footers, and the links work.

### Exercise 1 - Predict, then try

Before you try them, write down what you think each of these addresses will show. Then type them into the address bar, one at a time.

```text
http://localhost:5173/classes/
http://localhost:5173/classes
http://localhost:5173/classes/kiln/
```

<details>
<summary>Solution</summary>

The first and the last show the classes page and the kiln page, as expected. The middle one, without the slash at the end, shows the home page. The development server could not find a file called `classes`, and instead of an error, it falls back to the home page. That is helpful for some kinds of apps, but confusing for ours. So when you link to a page in a folder, end the link with a `/`, like our nav links do.

</details>

### The build

The development server is a helper for you while you work. It is not what you put on the web. For that, you build the site:

```text
npm run build
```

If you open `package.json`, you can see that this runs `tsc && vite build`. First `tsc` checks all your TypeScript, and only if there are no errors does `vite build` turn your project into plain HTML, CSS and JavaScript in a new folder called `dist` (short for "distribution"). The `dist` folder is the finished site, and it is what goes on the web.

### Exercise 2 - Predict the dist folder

Run `npm run build`. Before you open `dist`, write down which files you expect to find in it. Then look.

<details>
<summary>Solution</summary>

You find something like this (the random letters in the file names will differ):

```text
dist/
  index.html
  favicon.svg
  assets/
    index-D8yXUWzR.css
    index-K2TVDyzy.js
```

The home page is there, but `classes/index.html` and `classes/kiln/index.html` are gone, and the build did not complain at all. The JavaScript for the class list and the kiln schedule is missing too, since no page that Vite packed needed it.

</details>

That is the second sentence of this lesson. When Vite builds, it starts from a list of pages, follows every `<script>` and `<link>` in them, and packs what it finds. Out of the box, that list has one page on it: `index.html`. Our two other pages were never on the list, so nothing led Vite to them.

The trap is that you would not notice this while developing, because the development server finds any file you ask for. You would only notice when the site is online, and two of its three pages say "Page not found".

<details>
<summary>Rabbit hole: what about npm run preview?</summary>

`npm run preview` starts a small server that shows you the contents of `dist`, so you can check the build before it goes online. It is a good habit. But with the missing pages, it does the same as in Exercise 1: `/classes/` cannot be found, so it quietly shows the home page instead. If every page in your preview suddenly looks like the home page, look in the `dist` folder.

</details>

### Writing the packing list

In the top folder of the project (next to `package.json`), make a new file called `vite.config.ts`:

File: `vite.config.ts`

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    rolldownOptions: {
      input: {
        home: 'index.html',
        classes: 'classes/index.html',
        kiln: 'classes/kiln/index.html',
      },
    },
  },
});
```

This is the list. `input` names every page Vite should start from. The names on the left (`home`, `classes`, `kiln`) are labels you choose yourself, and Vite uses them when it names the JavaScript files it makes. The paths on the right are where the pages are, counted from the top folder of the project.

Run `npm run build` again and look in `dist`:

```text
dist/
  index.html
  favicon.svg
  classes/
    index.html
  classes/kiln/
    index.html
  assets/
    (CSS and JavaScript files)
```

All three pages are packed. Open `dist/classes/kiln/index.html` in VS Code and look at the `<script>` tag: it now points at a `.js` file in `/assets/`, not at your `.ts` file. That is the build at work.

Check the result with `npm run preview` and the address it shows (usually `http://localhost:4173/`). All three pages should work, lists and footers included.

<details>
<summary>Rabbit hole: rollupOptions or rolldownOptions?</summary>

Older versions of Vite used a tool called Rollup to build, and the setting was called `build.rollupOptions`. Vite 8 uses a newer tool called Rolldown, and the setting is now called `build.rolldownOptions`. The old name still works for now, but it is marked as outdated. You will see `rollupOptions` in lots of tutorials and answers online, so now you know they mean the same thing.

</details>

### Exercise 3 - When the build says no

Make each of these small mistakes, one at a time, and run `npm run build`. Predict first what will happen, and undo the mistake before you try the next one.

1. In `src/data.ts`, change `spotsLeft: 4` to `spotsLeft: 'four'`.
2. In `vite.config.ts`, misspell `classes/kiln/index.html` as `classes/kilns/index.html`.

<details>
<summary>Solution</summary>

The first one is stopped by `tsc`, before Vite even starts:

```text
src/data.ts(15,57): error TS2322: Type 'string' is not assignable to type 'number'.
```

The numbers in brackets are the line and the column of the mistake. The broken site never gets built, so it can never go online.

The second one is stopped by Vite, which cannot find a page that is on the list:

```text
[UNRESOLVED_ENTRY] Cannot resolve entry module classes/kilns/index.html.
```

So the list works both ways: pages that are not on the list are left out, and pages that are on the list must exist.

One more thing that can stop `tsc` and surprise you: the settings Vite gave you also treat a variable you never use as an error (`'something' is declared but its value is never read`). Remove the variable, or use it, and the build goes through.

</details>

---

## Part 4 - On GitHub

`npm create vite` does not make a Git repository for you, so do that now. On github.com, make a new, empty repository called `pottery-club` (no README and no .gitignore, since you already have one). Then, in the terminal, in the project folder:

```text
git init
git add .
git commit -m "Pottery club with three pages"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/pottery-club.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your own GitHub username, or copy the exact address GitHub shows you on the page of the new repository. (GitHub Desktop works just as well, if that is what you are used to.)

Look at the repository on GitHub. There is no `dist` folder and no `node_modules` folder, and that is how it should be. Open `.gitignore`, and you find both of them listed. `node_modules` can be downloaded again at any time with `npm install`, and `dist` can be made again at any time with `npm run build`. Only your own source files go into Git.

But if `dist` is not on GitHub, how does the finished site get online? That is Netlify's job.

---

## Part 5 - Netlify

Netlify is a hosting service: it keeps your site on its servers and gives it an address on the web. What makes it handy for a project like ours is that it can watch your GitHub repository. Every time you push to `main`, Netlify downloads your code, runs `npm install` and `npm run build` on its own computers, and publishes the `dist` folder it gets. You never upload anything by hand.

### Connecting the repository

At the time of writing, the steps look like this. Netlify changes its menus now and then, so the wording may differ a little.

On your Netlify dashboard, open the **Add new project** menu and choose **Import an existing project**. Choose GitHub. Netlify asks for access to your GitHub account, and you can give it access to only the repositories you choose, so pick `pottery-club`. Then choose the `pottery-club` repository from the list.

Netlify now shows the build settings. It recognises Vite projects and suggests the right values by itself, but check them:

```text
Build command:     npm run build
Publish directory: dist
```

The build command is what Netlify runs, and the publish directory is the folder it puts online. These are exactly the two things you did by hand in Part 3. Leave the other settings as they are, and click the deploy button at the bottom.

### Watching it build

Netlify shows a deploy log while it works. It is worth reading once: you can see it install your packages, run `tsc`, run `vite build`, and list the files it made, all three pages included. After a minute or so, the project page shows the address of your site, something like `https://some-random-words-123abc.netlify.app`. Open it and click through all three pages. You can change the random name to something nicer in the project settings.

### Changing something, and pushing

Add a fourth class to the `classes` array in `src/data.ts`, build on your own computer to check that it works, then commit and push:

```text
npm run build
git add .
git commit -m "Add a new class"
git push
```

Go back to Netlify and watch a new deploy start by itself. When it is done, reload your site, and the new class is there.

### A word on the free plan

At the time of writing (December 2026), Netlify's free plan for new accounts gives you 300 credits a month, and every successful deploy to your live site uses 15 of them. That is about 20 updates a month, if nothing else uses your credits. A deploy that fails costs nothing. If you run out, Netlify pauses all the sites in your account, and you cannot deploy anything either, until your next monthly period starts (counted from the day you made your account). On the free plan, you cannot buy more credits to get out of it early. (Accounts made before September 2025 are on an older plan with different limits.)

That gives you two good habits. Run `npm run build` (and maybe `npm run preview`) on your own computer before you push, so you find the mistakes there and not on Netlify. And collect several small changes into one push, instead of pushing after every line.

<details>
<summary>Rabbit hole: the build works on my computer, but not on Netlify</summary>

Read the deploy log from the bottom up, since the error is usually near the end. Two common causes:

**A file name in the wrong case.** Windows and macOS usually do not care whether a file is called `Data.ts` or `data.ts`, but Netlify's build computers do. If your import says `./data.ts` and the file is called `Data.ts`, the build fails on Netlify only.

**The Node version.** Vite needs a fairly new version of Node. If the log complains about the Node version, go to the project configuration on Netlify, find **Environment variables**, and add a variable called `NODE_VERSION` with the value `22`. Then deploy again.

</details>

<details>
<summary>Rabbit hole: keeping the settings in a file</summary>

Instead of typing the build command and publish directory into Netlify's website, you can keep them in a file called `netlify.toml` in the top folder of your project:

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

Settings in this file win over the ones on the website. The nice thing is that they are saved in Git together with your code, so anyone who sets up the project later gets the right settings straight away. For a project as small as ours, the website settings are just as good.

</details>

---

## Self study task: a fourth page

Add an "About us" page at `/about/`, with a heading, a short paragraph, the nav and the footer. Add a link to it in the nav on all four pages. Give it its own TypeScript file, `src/about.ts`, which writes the number of classes into the paragraph, for example "We run 3 classes this season."

Check that it works with `npm run dev`, then build, look in `dist`, check with `npm run preview`, and push. Finally, check the live page on Netlify.

<details>
<summary>Hint</summary>

There are three places to touch, not two. The new page needs its HTML file and its TypeScript file, and it also needs to go on the packing list in `vite.config.ts`. If you forget the list, everything works with `npm run dev`, and the page is missing on Netlify.

</details>

<details>
<summary>Solution</summary>

Add `<a href="/about/">About us</a>` to the nav in `index.html`, `classes/index.html` and `classes/kiln/index.html`.

File: `about/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <link rel="stylesheet" href="/src/style.css" />
    <title>About us - Sunday Pottery Club</title>
  </head>
  <body>
    <nav>
      <a href="/">Home</a>
      <a href="/classes/">Classes</a>
      <a href="/classes/kiln/">Kiln schedule</a>
      <a href="/about/">About us</a>
    </nav>
    <main>
      <h1>About us</h1>
      <p id="class-count"></p>
    </main>
    <footer></footer>
    <script type="module" src="/src/footer.ts"></script>
    <script type="module" src="/src/about.ts"></script>
  </body>
</html>
```

File: `src/about.ts`

```ts
import { classes } from './data.ts';

/**
 * Writes how many classes the club runs into #class-count.
 */
function renderClassCount(): void {
  const paragraph = document.querySelector<HTMLParagraphElement>('#class-count');

  if (!paragraph) {
    throw new Error('The page has no #class-count paragraph.');
  }

  paragraph.textContent = `We run ${classes.length} classes this season.`;
}

renderClassCount();
```

File: `vite.config.ts`

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    rolldownOptions: {
      input: {
        home: 'index.html',
        classes: 'classes/index.html',
        kiln: 'classes/kiln/index.html',
        about: 'about/index.html',
      },
    },
  },
});
```

After `npm run build`, `dist` should have an `about` folder with an `index.html` inside. If it does, the live site will have it too after you push.

</details>

---

## Where this leaves you

The development server and the build are two different things. The server finds any page you ask for, but the build only packs the pages on its list, and you add pages to that list in `vite.config.ts`, under `build.rolldownOptions.input`. The build checks your TypeScript first, and then turns your project into plain files in `dist`.

`dist` stays out of Git, since Netlify makes its own copy every time you push to `main`, using `npm run build` and `dist` as its two settings.

The same steps work for any Vite project with more than one page: put each page in its own folder as an `index.html`, link with paths that start and end with `/`, put every page on the list, check the build on your own computer before you push, and let Netlify do the rest.

You will come back to this in JavaScript 2, with GitHub Pages and Vercel as well as Netlify, and with how to handle API keys when a site goes online. If you are curious, you can take a peek already: [It works on my machine](https://github.com/mitthrawnuruodo/fed2-js2-shorts/blob/main/Module-2/it-works-on-my-machine.md).
