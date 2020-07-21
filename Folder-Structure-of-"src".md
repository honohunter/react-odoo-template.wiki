As we sow in the ["What's inside?"](https://github.com/honohunter/react-odoo-template#whats-inside) section we talk about the files and directories at the top-level that we will see in this project.

The main folder that will contain all of the code related to what you will see on the front-end of your project such as your report/dashboard header or a page template which makes it the most important folder in the project because it will contain your code-splitting logic of the report/dashboard.

let's look at the files and the directories inside `/src` folder and explain the logic behind them (this logic is not fixed, it can be changed over time):

```
.
├── src
    ├── api
    ├── assets
    ├── components
    ├── containers
    ├── features
    ├── reducers
    ├── themes
    ├── app.jsx
    ├── index.html 
    ├── index.jsx
    ├── index.scss
```
1.  **`/api`**: This directory will contain one or a set of `.js` files that implement the communication between your report/dashboard and Odoo using HTTP requests, RPC calls, or something else. This communication handled by various libraries like [axios](https://github.com/axios/axios) or the default useFetch function provided by React, it's totally up to you how to implement this communication but it's preferable to use [axios](https://github.com/axios/axios) since it supports both [async/await](https://javascript.info/async-await) syntax also native [promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise).

2. **`/assets`**: This directory will contain all static assets that you will use in your report/dashboard like images, fonts, SVG's, ...etc.

3. **`/components`** : This directory will contain all stateless component in your project (see [this](https://programmingwithmosh.com/javascript/stateful-stateless-components-react/)).

4. **`/containers`** : This directory will contain all stateful component in your project (see [this](https://programmingwithmosh.com/javascript/stateful-stateless-components-react/)).

5. **`/features`**: (optional in case of [Redux](https://redux.js.org/) usage). This directory will hold the logic when [Redux](https://redux.js.org/) is used, basically for every stateful component there will be a `.js` file that implement the [Action](https://redux.js.org/basics/actions) that is produced by the component.

6. **`/reducers`**: (optional in case of [Redux](https://redux.js.org/) usage). This directory will contain [Reducers](https://redux.js.org/basics/reducers) which specify how the application's state changes in response to [Action](https://redux.js.org/basics/actions) sent to the [Store](https://link).

7. **`/themes`**: (optional). this folder will contain a `.js` files that hold your [css in js](https://cssinjs.org/) themes.