These instructions will guide you through the process of setting up a SEAMan clone for the first time.

## Prerequisites

Before continuing with this guide, make sure you have the following installed:

* [git](https://git-scm.com/)
* [node.js](https://nodejs.org)
* [Yarn](https://yarnpkg.com)
* [preact-cli](https://github.com/developit/preact-cli)

If you do not, install them in the order as outlined above. Links to installation instructions are included.

## Get the code

Clone the git repository available here on GitHub.

```sh
$ git clone https://github.com/nielsrowinbik/seaman
```

Once this is done, you will need to install dependencies.

```sh
$ cd seaman
$ yarn install
```

## Test your installation

To run a local development version of SEAMan, run the following command from inside your `seaman` folder. This will start up a live-updating development server on [http://localhost:8080](http://localhost:8080).

```sh
$ preact watch
```

## Create a production build

Once development is done, all your changes are committed and whatnot, create a production build to verify whether all your changes work.

```sh
$ preact serve
```

The above command will compile the files and start a production server for you to check the build out. If all you want is to build, run `preact build` instead.