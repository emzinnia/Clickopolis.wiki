# Contributing

You can contribute to Clickopolis in tons of way.

The first way is just by submitting issues and filing bugs here on Github. You should get feedback on your issue within the day. If you want to get involved with planning the game itself, you can check out the [Discord](http://www.discordapp.com/Clickopolis) or the [Trello Board](https://trello.com/b/5P2UNznU).

## Code

Clickopolis uses [Typescript](http://typescriptlang.org), a typed super set of Javascript that includes types, interfaces, better classes and other features. Learning Typescript is actually very straightforward, especially if you're familiar with Java or C#. We use [tslint](https://palantir.github.io/tslint/) to make sure typescript code follows a standard. The CSS is written using [Stylus](http://stylus-lang.com/), which is alot like Sass, except it works better with Node. HTML is mostly generated using ES6 templating strings.

The codebase itself...is a mess right now. Here's rundown of the structure

```
> dist
  > generated files (including bundle.js)
> node_modules (not checked into VC)
> src
  > img
  > scripts
    interface files
    data.[property].ts files
    index.ts
    utils.[property].ts files <- there are generally functions related to [property]
  > styles
    > stylus
  index.html
> typings
server.js
webpack.config.js & other config files
```

The main issue is that index.ts is *really* much larger than it should be, and things should be modularized more. An ideal index file should be no longer than 200 lines, excluding import statements. Alongside that, naming of certain files would make more sense, like switching `biome.ts` to `interface.biome.ts`.

I think that template files should also be moved out, but it might not be worth it. I think there are a lot of places where functions should be split it up. There should be more focus on functions without side-effects. There are some places where I'm dumb and used `document.querySelector` instead of the wrapper function `u.qs`. Oh, and if there are side-effects they should be obvious.

The game right now is mostly client-side, so a lot that needs to be fixed. Sever-side code would basically a) serve up the files fresh & hot, b) have a REST/GRAPHQL API for easily fetching game data, c) use sockets for multiplayer and probably other stuff I'm forgetting.

### Editor Recommendations

I'd personally suggest using Atom or Sublime Text because they both support tslint, which makes linting a lot easier. Typestrong's Typescript plugin for Atom is A+ and a must-have.

### Streamlining the Build Process

Another thing that needs to be done is fixing the build process. For example, there's no real reason to generate independent css files by running the `stylus` command, it's really inefficient. Webpack should be used to control and automate all of these things.

### Branching

When you want to contribute, start by making a new branch. You should name your branch based off this scehem

| Branch Name | Purpose |
|-------------|---------|
| `feature/**` | For additional features to the game |
| `experiment/**` | For experimental stuff, like laser grid capabilities |
| `refactor/**` | For code refactoring |
| `tests/**` | For code tests |
| `docs/**` | For documentation changes (most should happen in the wiki) |
| `[your-name]/**` | For miscellaneous code you write |

### Commits & Pull Requests

When you add a commit, my general advice is to either start with a verb or single word, ie `use logarithmic function for research growth` or `bugfix: game no longer crashes when you type in 'spooopy'`. Either is fine, just always ask yourself: will I know what x commit does if I read just the commit message a year from now? Pull Requests are pretty much the same in that regard. Usually, I'll take care of any PRs & merge-conflicts.

#### Testing

Alongside that, we need more testing for the code. Cause we have, like none, at all.

## Aesthetics

Art and music and UI can make or break a game and this is no exception. Check out the Trello for more details.

## Contributing Guidelines

Like any team, we're bound by a set of guidelines that create a healthy environment to code and collaborate in.

1. Don't just be not a jerk&mdash;_be actively kind_. What this means is try to help out where you can, especially for those who are new.
2. Be able to take criticism on your mostly preciously held ideas&mdash;and be able to do to the same for others.
3. Don't attack others. Don't talk shit about groups of people or other projects.
4. Don't leave sexually suggestive or aggressive comments.

Of course, all of these things are context-dependent. This isn't the most serious project in the world, so it's OKAY to joke about things. But if someone points out "hey you're being a jerk", you're probably being a jerk, and therefore violating rule #1.