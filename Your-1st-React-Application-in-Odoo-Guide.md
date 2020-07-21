Welcome everybody, in this guide you will learn how to integrate React.js with Odoo using this awesome template by creating a costume dashboard for HR module in Odoo.

this guide will assume that:
1. You have all require knowledge and skills of React framework.
2. Also you have knowledge of Odoo js framework.
3. Node.js is installed.
4. You have an instance of Odoo installed and configured.


### Get Started

First create an Odoo module with the following structure :

<pre>
<b>
+    ├── hr_dashboard
+        ├── controllers
+        ├── static
+            ├── js
+                ├── lib
+        ├── templates
+        ├── views
+        ├── __init__.py
+        ├── __manifest__.py
</b>
</pre>

Next go the outside the folder that you create the Odoo module on, clone the project and install dependencies.

```
git clone https://github.com/honohunter/react-odoo-template.git hr-dashboard-react
```

Open `package.json` and changes the following lines:

<pre>
{
<b>-  "name": "webpack-odoo-template",
+  "name": "hr-dashboard-react",</b>
   "version": "1.0.0",
   "private": true,
   "scripts": {
     "build": "webpack --config webpack.prod.js",
     "dev": "webpack-dev-server --open --config webpack.dev.js",
     "dev-odoo": "webpack-dev-server --open --config webpack.dev.odoo.js",
<b>-     "copy": "cpx 'dist/**' ../&lt;path/to/module&gt;/static/js/lib/"
+     "copy": "cpx 'dist/**' ../hr_dashboard/static/js/lib/"</b>
   },
  ...
  ...
  ...
</pre>

Then install project dependencies 

```
npm install
```

