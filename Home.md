## Import

**npm**:
```
npm i anabolicset
```
```javascript
import { AnabolicSet } from 'anabolicset/src/anabolicset'
```

**cdn**:
```html
<script src="https://cdn.jsdelivr.net/gh/ColonelParrot/AnabolicSet@latest/src/anabolicset.min.js"></script>
```
```javascript
const set = new AnabolicSet()
```

## Why is AnabolicSet different?

Unlike the native Set, AnabolicSet uses a serializer based approach similar to Java's `HashSet` and `hashCode`. This not only allows it to be extremely performant, but also allows custom comparison functionality.

For instance, if you wanted to have unique items based on their `id` property:

```javascript
const set = new AnabolicSet(items, (obj) => obj.id) // <-- serializer function
```
Under the hood, AnabolicSet will maintain uniqueness based on the returned value of the serializer function.

## Methods

- [all default `Set` methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#instance_methods) (except `values()`, replaced with `getValues()`)
- `addAll(...values)` - adds multiple rest parameters
- `getValues()` - returns an array of values in AnabolicSet
- `setValues(values)` - overwrite values with new values
- `setSerializer(serializer)` - set the new serializer function (**will not reserialize values**)
- `union(set, conflictHandler)` - gets the union of two sets. If there is a conflict (arising from differing serializers), `conflictHandler` will be called
- `intersect(set)` - gets the intersection of two sets
- `complement(set)` - gets the complement of two sets
- `isSubsetOf(set)` - checks if current set is a subset of parameter
- `isSupersetOf(set)` - checks if current set is a superset of parameter