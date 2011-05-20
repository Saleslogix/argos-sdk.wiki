
## Prerequisites

It is recommended that you read through the [[Creating An Application Module]] guide, the [[Creating A List View]] guide, and the [[Creating A Detail View]] guide, as we will be expanding on the information presented.

## Methods Of Customization

There are essentially three types of customizations: registered customizations, prototype customizations, and complete customizations.  The first, **registered customizations**, are customizations that are registered with the application and are applied to the layout of the detail and edit views.  Support for this type of customization for list views is planned for a future release.  

The second type of customization, **prototype customizations**, are customizations that are applied to a class's, generally a view's, prototype, and either extend the functionality of the view, or override it.  

The last type of customization, **complete customizations**, are complete custom views that live on their own.  This type of customization will be discussed later.

## Registered Customizations

The most common type of customization, *registered customizations*, are most commonly registered with the application, via the `registerCustomization` method, as part of a module's initialization process, specifically in the `loadCustomizations` method, e.g.:

```javascript
Mobile.Sample.ApplicationModule = Ext.extend(Sage.Platform.Mobile.ApplicationModule, {
	loadCustomizations: function() {
        Mobile.Sample.ApplicationModule.superclass.loadCustomizations.apply(this, arguments);
		
		this.registerCustomization('detail', 'account_detail', {
			at: function(row) { return row.name == 'Type'; },
			type: 'insert',
			where: 'before',
			value: {
				name: 'Region',
				label: 'region'
			}
		});
	}
});
```

The `registerCustomization` method takes three parameters: the customization set, the view id, and the customization object.  The first parameter, the customization set, is a well known string for each base view type that supports registered customizations, i.e., `detail`, `edit`, and later `list`.  The customization set name is also exposed as the `customizationSet` property on instances of supported view types.  The second parameter is the identifier of the view to be modified.  A falsy can be passed for this parameter in order to register a customization for all views in a given set, though this use case is uncommon.  

The last parameter to the `registerCustomization` method, is the customization object and it describes where the change should be made, how it should be made, and what to use for the change.  The `at` parameter defines where the change shoudl be made.  The value of this property should always be a function that returns a truthy value when a layout row of interest is found.  When customizations are being applied, the view's layout is processed top to bottom, with each row of the layout being passed to the `at` method, in sequence, and nested sections after all surrounding rows.  For example, consider the following layout:

```
+ layout
	+ sectionA
		- rowA
		+ sectionB
			- rowB
		- rowC
		- rowD
	+ sectionC
		- rowE
```

The `at` method for any customization would then receive the layout rows in the following order: 

```
sectionA -> rowA -> rowC -> rowD -> sectionB -> rowB -> sectionC -> rowE
```

After the location for the change has been determined, the type of change to make is specified by the `type` property on the customization object and can be one of four values: `remove`, `replace`, `modify`, `insert`.

The first type, `remove`, is fairly self explanatory; It will remove the matched layout row.  It is worth noting that `remove` is a "full stop" operation, i.e. any other change to that specific layout row will be ignored.

```javascript
this.registerCustomization('detail', 'account_detail', {
	at: function(row) { return row.name == 'LeadSource.Description'; },
	type: 'remove'
});
```

The second type, `replace`, is also a "full stop" operation, but instead of removing the row from the layout, it completely replaces the layout row with the value specified in the customization object's `value` property.

The third type, `modify`, takes the `value`, and applies it on top of the layout row, overwriting any properties with the same name.

```javascript
this.registerCustomization('detail', 'account_detail', {
	at: function(row) { return row.name == 'Fax'; },
	type: 'modify',
	value: {
		label: 'fax num'
	}
});
```

The last type, `insert`, does exactly that; it inserts the `value` as a completely new row in the layout.  Also, with this type, some additional control as to where the change should be made is provided, via the `change` property, which accepts the values `before` or `after`, the latter of which is the default if none is specified.  With the value of `before`, the new row will be inserted before the row matched by `at`, and with `after, it will be inserted after the matched row.

```javascript
this.registerCustomization('detail', 'account_detail', {
	at: function(row) { return row.name == 'Type'; },
	type: 'insert',
	where: 'before',
	value: {
		name: 'Region',
		label: 'region'
	}
});
```
