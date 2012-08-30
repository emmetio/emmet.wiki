
A brief description of new features of Emmet toolkit (ex-Zen Coding v0.8) 

## CSS

Emmet features advanced CSS support:

* You can write _numeric values_ (optionally with units) directly into abbreviation: `p10` → `padding: 10px`, `m0.5-10--15` → `margin: 0.5em 10px -15px`, `w100p` → `width: 100%`. Integer and float values are automatically suffixed with `px` and `em` units respectively. Multiple values can be separated with dash (use double dash for negative values) or units. For example, these abbreviations are equal: `p10-5--20`, `p10px5px-20px`. Both of them produces `padding: 10px 5px -20px`.
* Abbreviations prefixed with hyphen will automatically produce _vendor-prefixed CSS properties_. For example: `bdrs` will produce `border-radius` property, but `-bdrs` will produce a list of properties with `webkit`, `moz`, `ms` and `o` prefixes. By default, all properties that has [prefixed aliases](https://github.com/sergeche/zen-coding/blob/v0.7.1/javascript/resolvers/css.js#L115) will be outputted even with un-hyphened abbreviations, but this feature can be disabled in preferences. Also, you can use hyphen prefix to use cutting-edge CSS properties: every unknown abbreviation preceded with hyphen will produce CSS properties with all known vendor prefixes.
* _Gradient generator_: write gradient definition (`linear-gradient(...)` or simply `lg(...)`) as a value for any CSS property and run “Expand Abbreviation” action to get a vendor-prefixed list of gradient definitions.
* Unknown abbreviations are no longer expanded to HTML tags (e.g. `foo` → `<foo></foo>`), they are expanded into CSS properties: `foo` → `foo: ;`.

You can see more examples in unit tests:
* [CSS Resolver](https://github.com/sergeche/zen-coding/blob/v0.7.1/javascript/unittest/tests/css-resolver.js)
* [CSS Gradients](https://github.com/sergeche/zen-coding/blob/v0.7.1/javascript/unittest/tests/cssGradient.js)

### Yandex BEM filter

You you’re writing your HTML and CSS code in OOCSS-style, [Yandex’s BEM](http://coding.smashingmagazine.com/2012/04/16/a-new-front-end-methodology-bem/) style specifically, you will like this filter. It provides some aliases and automatic insertions of common block and element names in classes. For example: `.block_mod.-elem|bem` is the same abbreviation as `.block.block_mod>.block__elem`. More examples in [unit tests](https://github.com/sergeche/zen-coding/blob/v0.7.1/javascript/unittest/tests/filters.js#L19).

If you’re writing a lot of BEM code, you may want to make `bem` filter default for `html` syntax.

### Misc

* _Native OSX plugin_ available for popular editors: Espresso, Coda and TextMate. It provides faster performance and Preferences UI.
* _Extensions support_: you can easily extend Emmet with new actions and filters, written in JavaScript, as well as your own snippets. Just put `.js` and `.json` file into Extensions folder (in OSX plugin it an be defined in Preferences) and they will be automatically loaded when editor starts. For example, to add new snippets and abbreviations, create `snippets.json` file similar to [original one](https://github.com/sergeche/zen-coding/blob/v0.7.1/snippets.json) with your snippets only and put in into your Extensions folder.
* _“Lorem ipsum” generator_: just expand `lorem` or `lipsum` abbreviation (optionally with number suffix, indicating word count: `lorem10`) to generate random sentences. Check out these examples: `p>lipsum`, `a>lipsum10`, `ul>li*3>lipsum4`, `ul>lipsum*5`. 
* _Implicit tag names_: you don’t need to write tag names for most common structures, Emmet will resolve them for you depending on parent’s tag name. Check out these abbreviations: `.test`, `em>.test`, `ul>.item*3`, `table>.row$*2>.cell$*3`.
* New operator to climb one level up: `^`. Check out these abbreviations: `.header>.nav^.logo`,  `.header>.wrap>.nav^^.logo`.