# JavaScript Array Methods — ES6 Learning Playground

A React-based learning repository containing seven standalone JavaScript examples for transforming, selecting, searching, iterating over and aggregating arrays of objects. The examples use the same small product dataset so learners can compare the behavior of each method directly.

## Contents

- [Learning objectives](#learning-objectives)
- [Technology stack](#technology-stack)
- [Architecture](#architecture)
- [Dataset](#dataset)
- [Method reference](#method-reference)
- [Implementation walkthrough](#implementation-walkthrough)
- [Getting started](#getting-started)
- [Known limitations](#known-limitations)
- [Suggested exercises](#suggested-exercises)

## Learning objectives

Understand callback-based array operations, distinguish transformations from predicates, recognize short-circuit evaluation, and choose the appropriate method for a particular problem. This is a learning playground rather than a production shopping application.

## Technology stack

| Technology | Role |
|---|---|
| JavaScript | Array operations and callbacks |
| React 18 | Application shell |
| react-scripts 5.0.0 | Development server, bundling and test tooling |
| Testing Library | Existing test dependencies |

## Architecture

```mermaid
flowchart TD
    A["src/index.js"] --> B["App.js"]
    B --> C["Seven demonstration modules"]
    C --> D["Local product arrays"]
    D --> E["Array method callbacks"]
    E --> F["Console output"]
    B -. "Attempts to render modules as components" .-> G["Missing default exports"]
```

The modules each declare their own dataset and execute an array operation at module scope. They log the result rather than rendering a user interface. App.js currently imports them as React components, which is inconsistent with their implementation.

## Directory structure

```text
src/
  App.js
  App.css
  App.test.js
  index.js
  components/
    FilterArray.js
    MapArray.js
    FindArray.js
    ForEachArray.js
    SomeArray.js
    EveryArray.js
    ReduceArray.js
public/
package.json
package-lock.json
```

## Dataset

| Product | Price |
|---|---:|
| Bike | 100 |
| Tv | 200 |
| Album | 10 |
| Book | 5 |
| Phone | 500 |
| Computer | 1000 |
| Keyboard | 25 |

The examples use numeric prices without an explicit currency. Each module independently defines this array.

## Method reference

| Method | Result | Worst-case time | Additional output space |
|---|---|---|---|
| filter | Matching elements | O(n) | O(n) |
| map | Transformed elements | O(n) | O(n) |
| find | First match or undefined | O(n) | O(1) |
| forEach | undefined | O(n) | O(1) |
| some | Boolean | O(n) | O(1) |
| every | Boolean | O(n) | O(1) |
| reduce | Accumulated result | O(n) | O(1) for numeric sum |

Complexities assume constant-time callbacks and exclude the original array.

## Implementation walkthrough

### 1. FilterArray.js

Selects products priced at most 100 using `items.filter(item => item.price <= 100)`. Expected matches: Bike, Album, Book and Keyboard. The method creates a new shallow array and does not itself mutate the original.

### 2. MapArray.js

Projects each product into its name using `items.map(item => item.name)`. Expected result: Bike, Tv, Album, Book, Phone, Computer and Keyboard, in original order.

### 3. FindArray.js

Searches for the first product named Book. Expected result: `{ name: 'Book', price: 5 }`. Unlike filter, find returns one element or undefined and stops at the first match.

### 4. ForEachArray.js

Logs each price in order: 100, 200, 10, 5, 500, 1000, 25. forEach returns undefined; use map instead when a transformed array is needed.

### 5. SomeArray.js

Checks whether at least one product costs at most 100. Expected result: true. Evaluation can stop immediately after the first matching element.

### 6. EveryArray.js

Checks whether all products cost at most 100. Expected result: false because Tv costs 200. Evaluation stops at the first failing predicate.

### 7. ReduceArray.js

Aggregates prices with an initial accumulator of zero.

```js
const totalPrice = items.reduce((total, item) => total + item.price, 0);
```

Expected result: 1840. The callback receives the accumulated value and current item; the second argument to reduce is the initial accumulator, not a final value.

```mermaid
flowchart LR
    A["0"] --> B["100"] --> C["300"] --> D["310"] --> E["315"] --> F["815"] --> G["1815"] --> H["1840"]
```

## Getting started

Clone the repository:

```bash
git clone https://github.com/Manu577228/All-ArrayMethods-JS.git
cd All-ArrayMethods-JS
npm ci
```

The package provides npm start, npm run build and npm test. However, the current component import/export mismatch must be resolved before relying on the React application. To explore the existing standalone examples without that shell, run them individually using Node.js:

```bash
node src/components/FilterArray.js
node src/components/MapArray.js
node src/components/ReduceArray.js
```

The other four files can be executed in the same way.

## Validation checklist

- Compare console results against the dataset and expected values above.
- Check empty arrays: some returns false, every returns true, find returns undefined.
- Verify reduce with an explicit initial accumulator.
- Confirm that map and filter return new arrays.
- Resolve the component exports before testing the browser build.

## Known limitations

- App.js imports default exports that the seven demonstration modules do not provide.
- The examples log output rather than displaying React UI components.
- The dataset is duplicated across modules.
- Existing test tooling is present, but test and build execution have not been verified during this documentation review.
- Create React App is a legacy toolchain; migration is optional and outside this documentation change.

## Suggested exercises

1. Extract the shared dataset into a reusable module.
2. Render the results in React components with valid default exports.
3. Add a configurable price threshold and search input.
4. Combine filter and map to display affordable product names.
5. Add tests for empty input, missing products and boundary prices.
6. Compare reduce-based aggregation with an explicit loop.

## Further reading

- [MDN Array reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [React documentation](https://react.dev/)
- [More engineering projects](https://github.com/Manu577228?tab=repositories)

Documentation is based on the inspected source and package manifest. Expected outputs are derived from the code; runtime execution was not performed.
