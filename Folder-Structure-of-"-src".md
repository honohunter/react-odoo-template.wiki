As we sow in the ["What's inside?"](https://github.com/honohunter/react-odoo-template#whats-inside) section we talk about the files and directories at the top-level that we will see in this project.

The main folder that will contain all of the code related to what you will see on the front-end of your report/dashboard such as your report/dashboard header or a page template which makes it the most important folder in the project because it will contain your code-splitting logic of the report/dashboard.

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
1.  **`/api`**: This folder will contain one or a set of `.js` files that implement the communication between your report/dashboard and Odoo using HTTP requests, RPC calls or something else,     