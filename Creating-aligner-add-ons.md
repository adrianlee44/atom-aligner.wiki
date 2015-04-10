Aligner takes advantage of Atom's services. For more details about, check [Atom documentation](https://atom.io/docs/v0.186.0/creating-a-package#interacting-with-other-packages-via-services).

## package.json
Add `providedServices` property
```json
"providedServices": {
  "aligner.provider": {
    "versions": {
      "1.0.0": "getProvider"
    }
  }
}
```

## lib/main.coffee
```coffeescript
module.exports =
  config: provider.config

  activate: ->
    console.log 'activate aligner-css'

  getProvider: ->
		# return aligner add-on configuration
```

## Configuration
Configuration object passed back to aligner
```coffeescript
selector: ['.source.css', '.source.html', '.source.css.less']
id: 'aligner-css' # package name
config:
	':-alignment':
		title: 'Padding for :'
		description: 'Pad left or right of the character'
		type: 'string'
		default: 'right'
	':-leftSpace':
		title: 'Left space for :'
		description: 'Add 1 whitespace to the left'
		type: 'boolean'
		default: false
	':-rightSpace':
		title: 'Right space for :'
		description: 'Add 1 whitespace to the right'
		type: 'boolean'
		default: true
privateConfig:
	':-scope': 'key-value'
	'|-alignment': 'right'
```

#### selector
`selector` option is an array of language scopes the add-on supports.

For example, the above configuration will support CSS, HTML and LESS.

### id
`id` must be the same as the Atom package name

### config
`config` option is the same as defining setting for Atom packages. More documentation can be found [here](https://atom.io/docs/api/latest/Config#defining-settings-for-your-package)

### privateConfig
`privateConfig` option is config options that shouldn't be modified by users. Since these options don't require default value, title, description or type, the value is directly mapped to the key.

For example, the scope of `:` is 'key-value' and the alignment of `|` is right.
