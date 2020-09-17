# Directory Structure
## Project root (`/`)
The root folder simply houses all the config files we use for development, e.g. `package.json`, `webpack.config.js`, etc. We probably won't need to edit anything in here, unless we're installing packages or something.

## Client Code (`/src/client`)
Currently there isn't much in here but this will be where all our React components are stored. All the code in here will eventually be compiled and bundled into a single `main.js` file (see __Compiled Client Code__ below).

## Server Code (`/src/server`)
Similarly, this is where all our server code will go. Our Express app (`/src/server/app.js`) is in this folder.

## Compiled Client Code & Static Assets (`/dist`)
This folder is for all the assets we want to be available on the client-side. The Express app serves everything inside the dist folder, so for example, if we had a file called `file.jpg` in this folder, we would be able to access it by going to `http://localhost:3000/file.jpg`. Currently there are two main files here: `index.html` (our landing page), and `main.js` (all our compiled React code that `index.html` uses).

# Tech Stack
## Server:
- __Language__: JS (Node.js) with Flow
- __Framework__: Express
- __Client-server communication__: Websockets (Socket.IO)

## Client:
- __Language__: JSX with Flow
- __Framework__: React

# Tools
## Building the Project
1. Webpack

## Code Quality
1. Prettier
2. Flow

## Developer Productivity
1. Nodemon