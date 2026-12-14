# Installation Procedures on Popular Frameworks


# 1. Node.js

## 1.1 Prerequisites

Before installing Node.js, ensure that the following requirements are met:

- **Operating System:** Windows 10 / Windows 11.
- **Internet Connection:** Required to download the installer.
- **Administrator Permissions:** Required to install software on the system.
- **Web Browser:** Required to access the official Node.js website.

## 1.2 Installation Procedure

**Step 1: Download Node.js**

1. Visit the official website: https://nodejs.org/en/download
2. Select the **LTS (Long Term Support)** version.
3. Choose Windows as the operating system.
4. Select the Windows Installer (`.msi`) option.
5. Download the installer.

**Step 2: Run the Installer**

1. Open the downloaded `.msi` file.
2. Click **Next** to start the installation.
3. Accept the license agreement.
4. Select the installation location or keep the default location.
5. Ensure that the following components are selected:
   - Node.js runtime
   - npm package manager
   - Add to PATH
6. Click **Next** and then **Install**.
7. Wait for the installation to complete.
8. Click **Finish**.

## 1.3 Verify Node.js Installation

1. Open Command Prompt (CMD) or PowerShell.
2. Execute the following command to verify the Node.js installation:

```bash
node -v
```

3. Execute the following command to verify the NPM installation:

```bash
npm -v
```

4. If both commands display version numbers, Node.js and NPM have been installed successfully.

**Expected Output:**

```text
vXX.XX.X
XX.XX.X
```


## 1.4 Test Node.js Execution

1. Create a folder named `NodeTest`.
2. Open the folder in VS Code.
3. Create a JavaScript file named `app.js`.
4. Add the following code:

```javascript
console.log("Node.js is working successfully!");
```

5. Open the integrated terminal.
6. Execute the following command:

```bash
node app.js
```

**Expected Output:**

```text
Node.js is working successfully!
```

**Result:** Node.js and NPM have been successfully installed and verified.

---

**Official References:**

- Node.js: https://nodejs.org/en/download
- NPM Documentation: https://docs.npmjs.com/



# 2. Express.js

## 2.1 Prerequisites

Before installing Express.js, ensure that the following software is available:

- **Node.js:** Required to execute JavaScript on the server.
- **NPM:** Required to install and manage Express.js and other dependencies.
- **Code Editor:** VS Code or any suitable code editor.
- **Command Prompt / Terminal:** Required to execute installation commands.
- **Internet Connection:** Required to download Express.js packages.

**Note:** Express.js is a Node.js framework. Therefore, Node.js and NPM must be installed before installing Express.js.

## 2.2 Installation Procedure

**Step 1: Create a Project Folder**

1. Create a folder named `ExpressProject`.
2. Open the folder in VS Code.
3. Open the integrated terminal.

**Step 2: Initialize the Node.js Project**

Execute the following command:

```bash
npm init -y
```

- Initializes a new Node.js project.
- Creates a `package.json` file containing project information and dependency details.

**Step 3: Install Express.js**

Execute the following command:

```bash
npm install express
```

- Downloads and installs Express.js.
- Adds Express.js to the project's dependencies.
- Creates a `node_modules` folder containing the installed packages.

**Step 4: Create a Server File**

1. Create a JavaScript file named `app.js`.
2. Add the following code:

```javascript
const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Express.js is working successfully!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

## 2.3 Verify Express.js Installation

**Step 1: Start the Express Server**

Execute the following command in the terminal:

```bash
node app.js
```

**Expected Terminal Output:**

```text
Server running on port 3000
```

**Step 2: Verify Through a Web Browser**

1. Open your web browser.
2. Enter the following URL:

```text
http://localhost:3000
```

3. Check whether the following message appears:

```text
Express.js is working successfully!
```

**Result:** Express.js has been successfully installed and verified by running a basic web server.

---

**Official References:**

- Express.js: https://expressjs.com/
- Express.js Installation Guide: https://expressjs.com/en/starter/installing.html
- NPM: https://www.npmjs.com/


# 3. React.js

## 3.1 Prerequisites

Before installing React.js, ensure that the following requirements are met:

- **Node.js:** Required to execute JavaScript and run the development environment.
- **NPM:** Required to install and manage React and other project dependencies.
- **Code Editor:** VS Code or any suitable code editor.
- **Command Prompt / Terminal:** Required to execute installation commands.
- **Internet Connection:** Required to download React and Vite packages.
- **Node.js Version:** Vite requires Node.js version 20.19+ or 22.12+.

## 3.2 Installation Procedure

**Step 1: Create a React Project**

1. Open VS Code.
2. Create or select a folder where you want to store your React projects.
3. Open the integrated terminal.
4. Execute the following command:

```bash
npm create vite@latest my-react-app -- --template react
```

- Creates a new React project named `my-react-app`.
- Uses Vite to configure the React development environment.
- Generates the required project structure and configuration files.

**Step 2: Navigate to the Project Folder**

Execute the following command:

```bash
cd my-react-app
```

This moves the terminal into the newly created React project directory.

**Step 3: Install Project Dependencies**

Execute the following command:

```bash
npm install
```

- Downloads and installs the required dependencies.
- Installs React, React DOM, Vite and other packages specified in `package.json`.
- Creates the `node_modules` folder.

**Step 4: Start the Development Server**

Execute the following command:

```bash
npm run dev
```

- Starts the Vite development server.
- Compiles and serves the React application.
- Displays a local URL where the application can be accessed.

## 3.3 Verify React.js Installation

**Step 1: Check the Terminal Output**

After executing `npm run dev`, the terminal displays an output similar to:

```text
VITE ready

Local: http://localhost:5173/
```

**Step 2: Open the Application**

1. Open a web browser.
2. Enter the following URL:

```text
http://localhost:5173/
```

3. The default Vite + React welcome page should appear.

**Step 3: Verify React Installation**

1. Open the `src` folder inside the React project.
2. Locate the `App.jsx` file.
3. Replace its existing content with:

```jsx
function App() {
    return (
        <h1>React.js is working successfully!</h1>
    );
}

export default App;
```

4. Save the file.
5. Check the browser to see whether the updated message appears.

**Expected Output:**

```text
React.js is working successfully!
```

**Result:** React.js has been successfully installed and verified using Vite.

---

**Official References:**

- React.js: https://react.dev/
- Vite: https://vite.dev/guide/
- React Installation Guide: https://react.dev/learn/build-a-react-app-from-scratch



# 4. Angular

## 4.1 Prerequisites

Before installing Angular, ensure that the following requirements are met:

- **Node.js:** Required to execute JavaScript and run Angular development tools. Use a version supported by the Angular release.
- **NPM:** Required to install and manage Angular packages and dependencies.
- **Code Editor:** VS Code or any suitable code editor.
- **Command Prompt / Terminal:** Required to execute Angular CLI commands.
- **Internet Connection:** Required to download Angular CLI and project dependencies.

## 4.2 Installation Procedure

**Step 1: Install Angular CLI**

Angular CLI (Command Line Interface) is a tool used to create, develop, test and maintain Angular applications.

Open the Command Prompt or VS Code terminal and execute:

```bash
npm install -g @angular/cli
```

- Installs Angular CLI globally on the system.
- Makes the `ng` command available for creating and managing Angular projects.
- The `-g` option indicates a global installation.

**Step 2: Verify Angular CLI Installation**

Execute the following command:

```bash
ng version
```

This displays the installed Angular CLI version and other environment information.

**Step 3: Create a New Angular Project**

Execute the following command:

```bash
ng new my-angular-app
```

- Creates a new Angular workspace named `my-angular-app`.
- Generates the initial Angular application and required configuration files.
- Installs the necessary project dependencies.

**Note:** During project creation, Angular CLI may ask configuration questions, such as whether to enable routing and which stylesheet format to use. Select your preferred options or accept the defaults.

**Step 4: Navigate to the Project Folder**

Execute:

```bash
cd my-angular-app
```

This moves the terminal into the newly created Angular project directory.

**Step 5: Start the Angular Development Server**

Execute:

```bash
ng serve --open
```

- Starts the Angular development server.
- Compiles the application.
- Monitors source files for changes.
- Automatically opens the application in your default browser.

## 4.3 Verify Angular Installation

**Step 1: Check the Terminal Output**

After executing `ng serve --open`, the terminal should display a message similar to:

```text
Watch mode enabled.

Local: http://localhost:4200/
```

**Step 2: Open the Application**

If the browser does not open automatically:

1. Open your web browser.
2. Enter the following URL:

```text
http://localhost:4200/
```

3. The default Angular welcome page should appear.

**Step 3: Verify Angular Application**

1. Open the Angular project in VS Code.
2. Locate the `src/app` folder.
3. Open the root component file (commonly `app.ts` in newer Angular projects).
4. Modify the component template to display a simple message.

For example, if the project uses a separate `app.html` template file, replace its content with:

```html
<h1>Angular is working successfully!</h1>
```

5. Save the file.
6. Check the browser for the updated message.

**Expected Output:**

```text
Angular is working successfully!
```

**Result:** Angular CLI has been successfully installed, and an Angular application has been created and verified.

---

**Official References:**

- Angular: https://angular.dev/
- Angular Installation Guide: https://angular.dev/installation
- Angular CLI Documentation: https://angular.dev/tools/cli



# 5. MongoDB

## 5.1 Prerequisites

Before installing MongoDB, ensure that the following requirements are met:

- **Operating System:** Windows 10 / Windows 11 (64-bit).
- **Internet Connection:** Required to download MongoDB.
- **Administrator Permissions:** Required to install and configure the MongoDB service.
- **Code Editor:** VS Code or any suitable code editor (optional).
- **Command Prompt / Terminal:** Required to execute MongoDB commands.
- **Available Disk Space:** Required to store the database files.

## 5.2 Installation Procedure

**Step 1: Download MongoDB Community Server**

1. Visit the official MongoDB website: https://www.mongodb.com/try/download/community
2. Select the required MongoDB version.
3. Choose Windows as the operating system.
4. Select **MSI** as the installation package.
5. Click Download.

**Step 2: Run the Installer**

1. Open the downloaded `.msi` file.
2. Click **Next** to begin the installation.
3. Accept the license agreement.
4. Select **Complete** as the setup type.
5. Click Next.

**Step 3: Configure MongoDB Server**

1. Select **Install MongoD as a Service**.
2. Keep the default service name as `MongoDB`.
3. Keep the default data directory and log directory unless you have a specific reason to change them.
4. Click Next.

- Installing MongoDB as a Windows service allows the database server to run in the background.
- The service can start automatically when Windows starts.

**Step 4: Install MongoDB Compass (Optional)**

1. Select the **Install MongoDB Compass** option.
2. Click Next.
3. Click Install to begin the installation.
4. Wait for the installation to complete.
5. Click Finish.

**Note:** MongoDB Compass is a graphical user interface (GUI) used to view databases, collections and documents. It is optional and can be installed separately.

**Step 5: Install MongoDB Shell (Optional)**

MongoDB Shell (`mongosh`) is a command-line interface used to interact with MongoDB through commands.

1. Visit the official Shell download page: https://www.mongodb.com/try/download/shell
2. Select Windows 64-bit (10+) MSI.
3. Download the installer.
4. Open the downloaded file and follow the installation instructions.
5. Complete the installation.

**Note:** MongoDB Shell is not included with MongoDB Server by default. It is an optional tool and is not required if you use MongoDB Compass to interact with your database.

## 5.3 Verify MongoDB Installation

**Step 1: Verify MongoDB Server**

1. Open Command Prompt.
2. Execute the following command (replace `9.0` with your installed version if different):

```cmd
"C:\Program Files\MongoDB\Server\9.0\bin\mongod.exe" --version
```

3. If the command displays MongoDB version information, the server installation is successful.

**Step 2: Verify MongoDB Service**

1. Press `Windows + R`.
2. Type `services.msc` and press Enter.
3. Locate the service named **MongoDB**.
4. Check whether its status is **Running**.

If the service is stopped, right-click it and select Start.

Alternatively, open Command Prompt as Administrator and execute:

```cmd
net start MongoDB
```

**Step 3: Verify Using MongoDB Compass**

1. Open MongoDB Compass.
2. Enter the default local connection string:

```text
mongodb://localhost:27017
```

3. Click Connect.
4. If the connection is successful, Compass displays the available databases.

**Step 4: Verify MongoDB Shell (If Installed)**

Open a new Command Prompt and execute:

```bash
mongosh --version
```

This displays the installed MongoDB Shell version.

To connect to the local MongoDB server, execute:

```bash
mongosh
```

If the connection is successful, the MongoDB shell prompt appears.

**Result:** MongoDB Community Server has been successfully installed and verified. The database can be accessed through MongoDB Compass or MongoDB Shell.

---

**Official References:**

- MongoDB Community Server: https://www.mongodb.com/try/download/community
- MongoDB Installation Guide: https://www.mongodb.com/docs/manual/administration/install-community-windows/
- MongoDB Compass: https://www.mongodb.com/products/tools/compass
- MongoDB Shell: https://www.mongodb.com/try/download/shell
- MongoDB Shell Installation: https://www.mongodb.com/docs/mongodb-shell/install/
