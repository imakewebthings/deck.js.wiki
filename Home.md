Themes, extensions & tools available to work with your deck.js presentations.

## Visual Themes

The deck.js package has the following visual styles included: Swiss, Neon, and web 2.0. These are visible in the [demo][demo].

Have a visual theme you want to share? Make a GitHub repo and share it here.

* [mnml][vt1] by [duijf][g18]: Simple theme with a tad of class
* [mozilla][vt2] by [groovecoder][g24]: A theme based on Mozilla's Sandstone styleguide

## Transition Themes

The deck.js package has the following transition styles included: Fade, Vertical Slide, and Horizontal Slide. These are visible in the [demo][demo].

* [deck.js-transition-cube][tt1] by [mikeharris100][g8]: A 3D rotating cube transition.

## Extensions

* [deck.js-codemirror][e1] by [iros][g1]: Integrates [codemirror][l1] into deck.js, giving you editable, executable, syntax highlighted code snippets right inside your slides.
* [deck.remote.js][e2] by [seppo0010][g2]: Uses node.js to give speakers a remote view to control slides, have a stopwatch, keep notes, and preview next slide.
* [deckjs-remote][e3] by [chrisjaure][g3]: Control your deck remotely through a node.js service. Presenters can use the [publicly available service][e3.1] or host it themselves.
* [deck.gotonumkey.js][e4] by [KingHenne][g4]: A small extension that lets you jump to any slide by pressing the corresponding number key(s). 
* [CoderDeck][e5] by [cykod][g5]: A deck.js extension and packaging script that uses CoderMirror2 to create interactive live-coding presentations for the web. [Sample Deck][l3].
* [deck.events.js][e6] by [mikeharris100][g8] (Original [Gist][l4] by [imakewebthings][g9], inspired by [teddziuba][g10]): A simple extension to trigger events when a slide becomes the current, previous or next slide.
* [deck.js-markdown][e7] by [tmbrggmn][g11]: A deck.js extension that adds support for Markdown syntax in slide contents. 
* [deck.ext.js][e8] by [barraq][g12] provides: 
  - A set of extensions:
      - `Deck.toc.js` provides a support for managing and displaying TOC information,
      - `Deck.asvg.js` allows to include animated SVG based schema to the slides,
      - `Deck.clone.js` allows to clone any Deck presentation (the master) into any other popup windows (the clones). Cloned deck windows will follow the same navigation as the master. This extension is useful when used with the `Deck.notes.js` which allows to toggle speaker notes view: the master deck will display the slides while the cloned deck will display the speaker notes.
      - `Deck.notes.js` allows to toggle speaker notes view. Notes are added per slide using a simple div with the "notes" class.
  - themes:
      - A beamer like theme
  - and use cases for Deck.js

* [deck.js Extensions][e25] by [twitwi][g28]. Descriptions, demos and download bundle [on his home page][l6]. Provides new extensions:
  - `deck.includedeck`: boilerplate-free presentation files (include this extension only and select a profile)
  - `deck.progress.js`: improved status extension, allow for fancy progress indicators
  - `deck.fit.js`: maintain slide size despite changes in viewport size
  - `deck.svg.js`: robustly load SVG with options (CSS friendly, etc)
  - `deck.anim.js`: easy way to animate your slides and svg images
  - `deck.step.js`: use up and down keys to navigate past sub-slides to the next main slide
  - `deck.smartsyntax.js`: neat way to create slides (going beyond markdown)
  - `deck.simplemath.js`: latex equations in slides
  - `deck.clone.js`: clone the display to another browser window, to have a presenter view
  - `deck.timekeeper.js`: show a timer (presenter view) and records timing (for rehearsal and debriefing)
  - `deck.metadata.js`: reuse HTML title and metadata within your slides (e.g., title page, footer)
  - `deck.attribution.js`: easily attribute the sources of your images
  - `deck.container-styling.js`: easily change the style of the deck container (allow for hiding the status)



* [deck.console-notes.js][e9] by [mikeharris100][g8]: A very simple extension for logging presenter notes to the console.
* [deck.pointer.js][e10] by [mikeharris100][g8]: An extension to display a "laser" pointer (just a small trail of red dots which follows the mouse).
* [deck.presenterview.js][e11] by [stvnwrgs][g14] : A super easy to use presentation view, with notes and the next slide.
* [deck.blank.js][e12] by [mikek70][g16]: A simple extension to blank/unblank the current slide by pressing 'b', to draw the attention back to the presenter
* [deck.blank.js][e17] by [knittl][g22]: Allows to show black or white shims at the press of a button, which users are familiar with from other popular presentation software.
* [deck.search.js][e13] by [markahon][g17]: A search extension: Simple text search from slides or search by slide number.
* [deck.automatic.js][e14] by [rchampourlier][g19]: A deck.js extension that enables playing the slides automatically.
* [deck.scroll.js][e15] by [carpeliam][g20]: Adds the ability to navigate through slides by means of scrolling the page.
* [deck.zoom.js][e16] by [grayside][g21]: Go to the first slide with "Home", the last slide with "End", mark a slide with "b", and return to it with "r".
* [deck.annotate.js][e18] by [nemec][g23]: Allow live annotation of slides using multiple shapes, colors, and sizes.
* [deck.lazyload.js][e19] by [nemec][g23]: Load deck.js slides lazily using ajax. Consequently, lets slides be separated into individual .html files.
* [deckjs-iframes][e20] by [groovecoder][g24]: Deferred and dynamic loading of iframe elements to optimize decks with iframes
* [deck.split.js][e21] by [houqp][g15]: Split long slides into multiple small slides with the same title.
* [deck.onepage.js][e22] by [cyberCode][g25]: Display slideshow as a single page, with slides separated 
by a horizontal rule.
* [deck.narrator.js][e23] by [klamping][g26]: Adds the ability to have an audio narration track to your slides. More details in the [blog post about it](http://html5hacks.com/blog/2013/06/17/add-narration-to-your-slide-deck-with-html5-audio/).
* [deck-jade][e24] by [epower][g27]: a deck.js boilerplate slide set with a bower install file for dependencies.
* [deck-js-panorama][e26] by [braandl][g29]: a deck.js extension to easily create a panoramic background.
## Tools

* [deckem][t1] by [DamonOehlman][g6]: [Jade][l2] templating for deck.js.
* [markdown2deckjs][t2] by [ulf][g7]: Write your slides in Markdown and convert them into a full working deck.
* [deck.js Slide Show (S9) Pack][t3]: Write your slides in Markdown or Textile and use the Slide Show (S9) Ruby gem to generate your deck.
* [deckpad][t4] by [calvinmetcalf][g13]: write your slides in what ever language you want and deploy them with [docpad][l5].
* [asciidoc-deckjs][t5] by [houqp][g15]: Write your slides in Asciidoc with extra support for code highlighting.
* [deck.rb][t6]: Write slides in Markdown and see your slideshow at http://localhost:4333. Supports relative images, multiple files, and showoff-style slide break directives.
* [remote-impress][t7]: Remote Impress.js and Deck.js presentation controller. Allows to use phone for switching slides.
* [keydown][t8]: Another Ruby gem to write slides in Markdown (Slidedown- and Showoff-style) and generate a single-file HTML presentation. Has solid defaults, uses Codemirror and allows for custom CSS, JS, and any deck.js themes.
* [Slidify][t9]: An R package to create, customize and publish reproducible HTML5 slides from markdown. Slidify supports multiple slide frameworks including deck.js, shower, google-io2012, html5slides, showoff etc.
* [Jekyll & deck.js][t11]: Jekyll skeleton for creating presentations with deck.js. Long feature list includes modern tooling, asset pipeline, remote control, MathJax, and more.

## Platforms based on deck.js
* [SlideWiki][t10]: A platform to create online presentations collaboratively.

[vt1]:https://github.com/duijf/mnml
[vt2]:https://github.com/groovecoder/deckjs-theme-mozilla

[tt1]:https://github.com/mikeharris100/deck.js-transition-cube

[e1]:https://github.com/iros/deck.js-codemirror
[e2]:https://github.com/seppo0010/deck.remote.js
[e3]:https://github.com/chrisjaure/deckjs-remote
[e3.1]:http://deckjs-remote.no.de
[e4]:https://github.com/KingHenne/deck.gotonumkey.js
[e5]:http://github.com/cykod/CoderDeck
[e6]:https://github.com/mikeharris100/deck.events.js
[e7]:https://github.com/tmbrggmn/deck.js-markdown
[e8]:https://github.com/barraq/deck.ext.js
[e9]:https://github.com/mikeharris100/deck.console-notes.js
[e10]:https://github.com/mikeharris100/deck.pointer.js
[e11]:https://github.com/stvnwrgs/presenterview
[e12]:https://github.com/mikek70/deck.js-blank
[e13]:https://github.com/markahon/deck.search.js
[e14]:https://github.com/rchampourlier/deck.automatic.js
[e15]:https://github.com/carpeliam/deck.scroll.js
[e16]:https://github.com/grayside/deck.zoom.js
[e17]:http://github.com/knittl/deck.blank.js
[e18]:https://github.com/nemec/deck.annotate.js
[e19]:https://github.com/nemec/deck.lazyload.js
[e20]:https://github.com/groovecoder/deckjs-iframes
[e21]:https://github.com/houqp/deck.split.js
[e22]:https://github.com/cybercode/org-slides
[e23]:https://github.com/klamping/deck.narrator.js
[e24]:https://github.com/epower/deck-jade
[e25]:https://github.com/twitwi/deck.js
[e26]:https://github.com/braandl/deck-js-panorama

[g1]:https://github.com/iros
[g2]:https://github.com/seppo0010
[g3]:https://github.com/chrisjaure
[g4]:https://github.com/KingHenne
[g5]:https://github.com/cykod
[g6]:https://github.com/DamonOehlman
[g7]:https://github.com/ulf
[g8]:https://github.com/mikeharris100
[g9]:https://github.com/imakewebthings
[g10]:https://github.com/teddziuba
[g11]:https://github.com/tmbrggmn
[g12]:https://github.com/barraq
[g13]:https://github.com/calvinmetcalf
[g14]:https://github.com/stvnwrgs
[g15]:https://github.com/houqp
[g16]:https://github.com/mikek70
[g17]:https://github.com/markahon
[g18]:https://github.com/duijf
[g19]:https://github.com/rchampourlier
[g20]:https://github.com/carpeliam
[g21]:https://github.com/grayside
[g22]:http://github.com/knittl
[g23]:https://github.com/nemec
[g24]:https://github.com/groovecoder
[g25]:https://github.com/cybercode
[g26]:https://github.com/klamping
[g27]:https://github.com/epower
[g28]:https://github.com/twitwi
[g29]:https://github.com/braandl

[l1]:http://codemirror.net/
[l2]:http://jade-lang.com/
[l3]:http://cykod.github.com/CoderDeck
[l4]:https://gist.github.com/1216527
[l5]:https://github.com/balupton/docpad
[l6]:http://home.heeere.com/tech-deckjs-ext.html

[t1]:https://github.com/DamonOehlman/deckem
[t2]:https://github.com/ulf/markdown2deckjs
[t3]:https://github.com/slideshow-s9/slideshow-deck.js
[t4]:https://github.com/calvinmetcalf/deckpad
[t5]:https://github.com/houqp/asciidoc-deckjs
[t6]:https://github.com/alexch/deck.rb
[t7]:https://github.com/edjafarov/remote-impress
[t8]:https://github.com/infews/keydown
[t9]:http://www.slidify.org
[t10]:http://slidewiki.aksw.org
[t11]:https://github.com/razor-x/jekyll-and-deck.js
[demo]:http://imakewebthings.github.com/deck.js/