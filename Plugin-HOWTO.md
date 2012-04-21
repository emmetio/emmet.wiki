Zen Coding v0.6 offers a new API for extending you editor with ZC actions. 

In order to add ZC support to your editor you have to do two things:

1. Implement Zen Editor interface
1. Write a simple controller that calls ZC actions on user interaction

## Implementing Zen Editor interface

Zen Coding is written in pure JavaScript and Python 2.5+, without any external dependencies. Both implementations are pretty identical and tries to follow best coding standards of their languages. This, all JavaScript methods are written in `camelCase` and Python methods are written in `snake_case`. For example, `zen_coding.expandAbbreviation()` in JavaScript is the same as `zen_coding.expand_abbreviation()` in Python.

The main problem for ZC is that every editor provides a different API for manipulating text buffer. Adding ZC support for new editor prior v0.6 was a very hard work: you had to rewrite every action (like "Expand Abbreviation") for your editor’s API, introducing inconsistencies and incompatibilities with newer versions of ZC core. But since v0.6, all ZC actions relies on standard editor interface:

* [for JavaScript](http://github.com/sergeche/zen-coding/blob/master/javascript/)zen_editor.js
* [for Python](http://github.com/sergeche/zen-coding/blob/master/python/zencoding/zen_editor.py)

Let’s create a sample JavaScript interface implementation for, say, [Komodo Edit](http://www.activestate.com/komodo/). (You can open the [existing plugin](http://github.com/sergeche/zen-coding/blob/master/plugins/komodo/zencoding/content/js/) for reference.)

(Remember the `camelCase` and `snake_case` differences between JavaScript and Python!)

Komodo provides a [decent API](http://docs.activestate.com/komodo/5.2/macroapi.html) for editor manipulation. The first thing you should know before writing implementation is that almost every modern editor allows you to edit multiple files. So there may be 10 opened text files, but only one of them is _active_: this is where you typing text right now. Many editors provide APIs with a collection of opened text buffers with a pointer to the active one. In Komodo, it’s `ko.views.manager.currentView`. In terms of Zen Editor interface, it’s a _context_ object. Setting up context object is the very first thing you should do before calling any ZC action. Let’s implement it:

```javascript
zen_editor = {
	this.context = null;
	
	// 'ctx' is a 'ko.views.manager.currentView' object
	setContext: function(ctx) {
		this.context = ctx;
	}
}
```

Pretty simple, isn’t it? Setting up context object is a good place to setup ZC core for current editor’s code style. Let’s change default ZC’s newline and indentation characters according to current editor. Komodo provides a `scimoz` object which holds important information:
	

```javascript
setContext: function(context) {
	this.context = context;
	this.scimoz = context.scintilla.scimoz;

 		// get indentation characters
	if (this.scimoz.useTabs) {
		indentation = '\t';
	} else {
		// using core zen_coding.repeatString() method to repeat string as many 
		// times as we need: zen_coding.repeatString('a', 4) -> 'aaaa'
		indentation = zen_coding.repeatString(' ', this.scimoz.indent);
	}
	
	// setup ZC core
	zen_coding.setVariable('indentation', indentation);

 		// get newline character
	switch (this.scimoz.eOLMode) {
		case 0: // windows
			zen_coding.setNewline('\r\n');
			break;
		case 1: // mac os classic 
			zen_coding.setNewline('\r');
			break;
		default: // unix 
			zen_coding.setNewline('\n');
	}
}
```

Okay! We’ve set up our context object. Now we have to implement the other methods. 

It’s pretty straightforward. For example, the `createSelection()` method is used creating a selection. Since Komodo’s API method `scimoz.setSel(start, end)` stands for this, we simply write:


```javascript
createSelection: function(start, end) {
	this.scimoz.setSel(start, end);
}
```


Every method has a little documentation describing how it should work. 

Let’s take a closer look at `replaceContent()` method. The `value` string argument might contain special string tokens, called **caret placeholders**. These tokens represent where your editor should place caret after pasting the generated code into your editor. 

For example, `replaceContent` might receive the following string:


```html
<a href="{%::zen-caret::%}">{%::zen-caret::%}</a>
```


The `{%::zen-caret::%}` token is a **caret placeholder**.  There are two places where you can put the caret. Some editors (like TextMate or Espresso) understand special token patterns, and use them for quick jumping between certain places with the Tab key. For editors like this, you can replace the internal caret placeholders with `$#` tokens, like so:

	
```html
<a href="$1">$2</a>
```


But, since Komodo doesn’t support Tab jumping, we have to:

1. remember index of the first caret token occurrence
1. remove these tokens from string, and 
1. call `setCaretPos()` method


```javascript
replaceContent: function(value, start, end) {
	...
	
	var caret_placeholder = zen_coding.getCaretPlaceholder(); // get '{%::zen-caret::%}', do not hardcode it!
	var caret_pos = this.getCaretPos(); // get current caret position
	
	// find new caret position
	var new_pos = value.indexOf(caret_placeholder);
	if (new_pos != -1) {
		caret_pos += new_pos; // adjust caret position
		value = value.split(caret_placeholder).join(''); // remove placeholders from string
	}

	this.scimoz.replaceTarget(value.length, value); // paste new content
	this.setCaretPos(caret_pos); // place caret
}
```


Take a look at `getSyntax()` method. Some editors provide APIs for getting current scope’s syntax (HTML, XML, CSS, etc.). 

Komodo has a `document.language` attribute that reflects current *document’s* syntax, but not the *scope*. If we’re editing CSS inside an HTML `<style>` tag, the editor still tells us we’re in `html` syntax. In this case, you can use ZC’s HTML matcher to get current tag. 

If it’s the `<style>` tag, change syntax to `css`:


```javascript
getSyntax: function(){
	
		var syntax = this.context.document.language.toLowerCase(),
			caret_pos = this.getCaretPos();

		if (syntax == 'html') {
			// get the context tag
			var pair = zen_coding.html_matcher.getTags(this.getContent(), caret_pos);
			if (pair && pair[0] && pair[0].type == 'tag' && pair[0].name.toLowerCase() == 'style') {
				// check that we’re actually inside the tag
				if (pair[0].end <= caret_pos && pair[1].start >= caret_pos)
					syntax = 'css';
			}
		}

	return syntax;
}
```

**Now we’re finished with a Zen Editor implementation.** 

Check out the [existing plugin](http://github.com/sergeche/zen-coding/tree/master/plugins) implementations to gain a better understanding how it works. There’s also ready-to-use code snippets.

## Writing a controller

After implementing Zen Editor interface, you have to call predefined ZC action, like "Expand Abbreviation", when user wants it (e.g. pressed a keystroke). In other words, you have to write a controller which set up your Zen Editor interface and run Zen Coding action. This is a pretty trivial part. Komodo has a [commandsOverlay.xul](http://github.com/sergeche/zen-coding/blob/master/plugins/komodo/zencoding/content/commandsOverlay.xul) file that defines which JavaScript function should be called when clicks on menu item or hit a keystroke:


```xml
<broadcaster
        id="cmd_zencoding_expand_abbreviation"
        key="key_cmd_zencoding_expand_abbreviation"
        desc="Zen Coding: Expand Abbreviation"
        oncommand="zen_controller.runAction('expand_abbreviation');"/>
```

As you can see, this item calls `zen_controller.runAction('expand_abbreviation')` method (defined in [zen_controller.js](http://github.com/sergeche/zen-coding/blob/master/plugins/komodo/zencoding/content/js/zen_controller.js)). The controller sets up the editor object and simply runs a predefined action:


```javascript
var zen_controller = {
	runAction: function(action_name) {
		zen_editor.setContext(ko.views.manager.currentView);
		zen_coding.runAction(action_name, zen_editor);
	}
}
```


Note that you have to pass `zen_editor` object to action. All actions have a mandatory _editor instance_ argument. But the _wrap_with_abbreviation_ action also requires another argument: the abbreviation. Since asking the user to enter something is an editor-dependent action, you have to use editor’s API to show a popup dialog, then pass entered value to action.

All actions are defined in [zen_actions.js](http://github.com/sergeche/zen-coding/blob/master/javascript/zen_actions.js) or [zen_actions.py](http://github.com/sergeche/zen-coding/blob/master/python/zencoding/zen_actions.py). 

Note that there’s slightly different implementations between the JavaScript and Python versions. In JS, all available actions are registered at the end of file with the `zen_coding.registerAction()` method. In Python, all actions are themselves functions, so you can refer to them by their names. 

For example, the `expand_abbreviation` action is:


```python
@zencoding.action
def expand_abbreviation(editor, syntax=None, profile_name=None):
	...
```


To call it, use `zen_coding.run_action('expand_abbreviation', zen_editor)`

That’s it! Now you’re ready to use Zen Coding in your favorite editor.


### Note for JavaScript users

JavaScript doesn’t have a standard way to manage packages (as Python does). So, in order to use Zen Coding, you’ll have to include all the `*.js` files from the `javascript` package in execution scope (including files in the `filters` subdirectory). Some editors (like PSPad) force you to use a single-file package. In this case, you have to concatenate all the required files in one. 

I do this with [Ant](http://ant.apache.org/). There’s a [build.xml](http://github.com/sergeche/zen-coding/blob/master/build.xml) file that describes which files should be concatenated (and in which order) for proper ZC initialization.


### Note for Python users

In Python, you have create instance of `ZenCoding` class first,  then set up the context:


```python
from zen_editor import ZenEditor

zen_editor = ZenEditor()
zen_editor.set_context(context)
```


Alternatively, you can simply pass a `context` object to the constructor:


```python
from zen_editor import ZenEditor

zen_editor = ZenEditor(context)
```
