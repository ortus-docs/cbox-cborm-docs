# new

Get a new entity object by entity name. You can also pass in a structure called `properties` that will be used to populate the new entity with.

The entity is created with `entityNew()` and then populated. bx-orm's `postNew` event, handled by the cborm event handler, autowires it with WireBox (if entity injection is enabled) and announces the `ORMPostNew` interception, before it is populated. This needs `eventHandling : true` and the cborm `eventHandler` in your `ormSettings`: see [ColdBox ORM Event Handler](../../../advanced/coldbox-orm-event-handler/README.md).

{% hint style="warning" %}
**Changed in cborm 6**: `new()` and a plain `entityNew()` autowire the entity and announce `ORMPostNew` the same way: **once**, from bx-orm's `postNew` event, through the cborm event handler. For `new()` this happens **before** the properties are populated (cborm 5 announced it after), and the service's own `eventHandling` property no longer applies to it.
{% endhint %}

## Returns

* This function returns the newly created entity

## Arguments

| Key                  | Type    | Required | Default | Description                                                                         |
| -------------------- | ------- | -------- | ------- | ----------------------------------------------------------------------------------- |
| entityName           | any     | true     | ---     |                                                                                     |
| properties           | struct  | false    | {}      | A structure of name-value pairs to populate the new entity with                     |
| composeRelationships | boolean | false    | true    | Automatically attempt to compose relationships from the incoming properties memento |
| nullEmptyInclude     | string  | false    | ---     | A list of keys to NULL when empty                                                   |
| nullEmptyExclude     | string  | false    | ---     | A list of keys to NOT NULL when empty                                               |
| ignoreEmpty          | boolean | false    | false   | Ignore empty property values on populations                                         |
| include              | string  | false    | ---     | A list of keys to include in the population from the incoming properties memento    |
| exclude              | string  | false    | ---     | A list of keys to exclude in the population from the incoming properties memento    |
| ignoreTargetLists    | boolean | false    | false   | Ignore target lists during population                                               |

## Examples

```javascript
// return empty post entity
var post = ormService.new("Post");
var user = ormService.new(entityName="User",properties={firstName="Luis", lastName="Majano", age="32", awesome=true});
var user = ormService.new("User",{fname="Luis",lname="Majano",cool=false,awesome=true});
```
